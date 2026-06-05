/**
 * AI Creative Studio v2
 * Estética: monocromática premium — Linear / Vercel v0 / Raycast / Stripe.
 * Layout 3 zonas: [ Rail 68px ] [ Canvas + Composer ] [ Inspector 280px ]
 */
import React, { useCallback, useEffect, useMemo, useRef, useState } from 'react';
import Head from 'next/head';
import Link from 'next/link';
import { motion, AnimatePresence } from 'framer-motion';
import toast, { Toaster } from 'react-hot-toast';
import {
  Sparkles, Image as ImageIcon, Video, Zap, FolderOpen, LayoutGrid,
  Upload, Command, ChevronDown, Check, X, Download,
  Maximize2, Wand2, Copy, Trash2, RefreshCw, Plus,
  CircleDollarSign, Layers, Building2, Palette,
  Play, SlidersHorizontal, Search, Filter, ArrowRight,
  Gauge, Type, TrendingUp, TrendingDown, Clock, Sparkle,
  Star, Sun, Moon, Settings, LogOut, ZoomIn, Menu,
  type LucideIcon,
} from 'lucide-react';
import { aiStudioAPI, type AiCreativeAsset, type AiCreativeFormat, type AiCreativeRequest, type AiMediaCostConfirmation } from '../../../services/aiStudioAPI';
import { growthAPI, type CreativeAsset as PersistedCreativeAsset } from '../../../services/growthAPI';
import { businessSubscriptionAPI, type BusinessAICreditPackCatalogItem } from '../../../services/api/businessSubscriptionAPI';
import { useTheme } from '../../../context/ThemeContext';

/* ───────────────────────────────────────────────────────
   Display font
   ─────────────────────────────────────────────────────── */
const DISPLAY = { fontFamily: "'Space Grotesk', sans-serif" } as const;

/* ───────────────────────────────────────────────────────
   Types
   ─────────────────────────────────────────────────────── */
type SectionId = 'create' | 'image' | 'video' | 'factory' | 'library' | 'templates' | 'brand' | 'credits';
type AssetState = 'generating' | 'done' | 'failed';
type AssetKind = 'image' | 'video';

interface Asset {
  id: string;
  kind: AssetKind;
  state: AssetState;
  prompt: string;
  model: string;
  ratio: string;
  tone: number;
  progress?: number;
  cost: number;
  url?: string;        // real generated media URL (image or video)
  jobId?: string;      // video generation job (for polling)
  persistedId?: string; // Mongo id after saving to the shared creative gallery
  sourceAssetId?: string;
  sourcePersistedId?: string;
  error?: string;      // failure message
  fav?: boolean;       // user favorited
  tags?: string[];     // persisted gallery tags, used for governed state like favorites
}

type StudioReferenceImages = NonNullable<AiCreativeRequest['referenceImages']>;

// Reference image attached to guide generation. We keep the local File so the
// Studio chat can send the actual visual reference to the backend.
interface RefImage { id: string; url: string; name: string; file?: File; mimeType?: string }

interface ModelOption {
  id: string;
  name: string;
  provider: string;
  badge: string;
  desc: string;
  cost: number;
  kind: AssetKind;
  tags: string[];
  speed: 'fast' | 'balanced' | 'quality';
  recommended?: boolean;
}

interface StudioFinnAssetRef {
  assetId: string;
  persistedId?: string;
  kind: AssetKind;
  prompt: string;
  model: string;
  ratio: string;
  url?: string;
  state: AssetState;
  sourceAssetId?: string;
  sourcePersistedId?: string;
}

interface ChatMsg {
  id: string;
  role: 'user' | 'assistant';
  content: string;
  streaming?: boolean;
  createdAt?: number;
  assetRefs?: StudioFinnAssetRef[];
}

// Composer creation mode:
//  - 'direct': user writes the exact prompt, generates as-is
//  - 'finn':   user describes loosely → Finn rewrites into an assertive
//              prompt → that refined prompt is what reaches the image/video API
type ComposerMode = 'direct' | 'finn';

// Live agent worklog / reasoning trace (Gemini-style "thinking" UI).
// Streamed step-by-step so the user sees the AI interpret → optimize →
// dispatch BEFORE credits are spent — governance against wasted retries.
type WorklogStatus = 'active' | 'done' | 'error';
interface WorklogStep {
  id: string;
  label: string;
  icon: LucideIcon;
  status: WorklogStatus;
  detail?: string;
}

type StudioFinnStreamMode = 'chat' | 'generation';
const STUDIO_FINN_HISTORY_KEY = 'studio-v2-finn-chat-history';
const STUDIO_FINN_HISTORY_LIMIT = 80;
const STUDIO_FAVORITE_TAG = 'studio:favorite';

/* ───────────────────────────────────────────────────────
   Static data
   ─────────────────────────────────────────────────────── */
const MODELS: ModelOption[] = [
  { id: 'nano-banana-2', name: 'Nano Banana 2', provider: 'Google', badge: 'G', desc: 'Imagem Google economica para alto volume', cost: 12, kind: 'image', tags: ['Produto', 'Texto'], speed: 'fast', recommended: true },
  { id: 'nano-banana-pro', name: 'Nano Banana Pro', provider: 'Google', badge: 'P', desc: 'Imagem premium com texto, briefing complexo e 4K', cost: 28, kind: 'image', tags: ['Texto', 'Premium', '4K'], speed: 'quality' },
  { id: 'nano-banana', name: 'Nano Banana', provider: 'Google', badge: 'G', desc: 'Imagem Google legada, rapida e previsivel', cost: 10, kind: 'image', tags: ['Rapido', 'Legado'], speed: 'balanced' },
  { id: 'imagen-4', name: 'Imagen 4', provider: 'Google', badge: 'I', desc: 'Imagem estatica Google para anuncios', cost: 18, kind: 'image', tags: ['Texto', 'Anuncio'], speed: 'quality' },
  { id: 'veo-3-lite', name: 'Veo 3.1 Lite', provider: 'Google', badge: 'V', desc: 'Video Google 720p de menor custo, com quote obrigatorio', cost: 80, kind: 'video', tags: ['Teste', 'Baixo custo'], speed: 'fast', recommended: true },
  { id: 'veo-3-fast', name: 'Veo 3.1 Fast', provider: 'Google', badge: 'V', desc: 'Video Google rapido para criativos premium', cost: 140, kind: 'video', tags: ['Premium', 'Rapido'], speed: 'balanced' },
  { id: 'veo-3', name: 'Veo 3.1', provider: 'Google', badge: 'V', desc: 'Video cinema premium com custo alto governado', cost: 260, kind: 'video', tags: ['Cinema', 'Premium'], speed: 'quality' },
  { id: 'motion-2', name: 'Motion 2.0 Lab', provider: 'Leonardo', badge: 'L', desc: 'Somente laboratorio temporario de video', cost: 40, kind: 'video', tags: ['Lab', 'Teste'], speed: 'balanced' },
];

const DEFAULT_VIDEO_MODEL = MODELS.find((model) => model.id === 'veo-3-lite')
  ?? MODELS.find((model) => model.kind === 'video')
  ?? MODELS[0];
const RATIOS = [
  { id: '1:1', label: 'Quadrado', w: 16, h: 16 },
  { id: '4:5', label: 'Feed', w: 14, h: 17 },
  { id: '9:16', label: 'Story', w: 11, h: 19 },
  { id: '16:9', label: 'Wide', w: 20, h: 11 },
];

const STYLES = ['Fotográfico', 'Cinema', '3D Render', 'Editorial', 'Minimalista', 'Vibrante'];

const PRESETS = [
  {
    id: 'p1', title: 'Produto em cena', desc: 'Seu produto inserido em qualquer ambiente', icon: ImageIcon,
    hint: 'meu produto sobre mesa de madeira, luz natural da manhã, foco suave no produto',
  },
  {
    id: 'p2', title: 'Anúncio com CTA', desc: 'Headline e CTA legíveis renderizados pela IA', icon: Zap,
    hint: 'banner premium com CTA "Garanta já" em destaque, tipografia bold, fundo escuro gradiente',
  },
  {
    id: 'p3', title: 'Produto premium', desc: 'Foto de estúdio com fundo profissional', icon: Sparkles,
    hint: 'foto de catálogo, fundo neutro gradiente suave, iluminação de três pontos, shadow drop',
  },
  {
    id: 'p4', title: 'Vídeo do produto', desc: 'Vídeo curto com movimento de câmera suave', icon: Video,
    hint: 'câmera orbita lentamente ao redor do produto, luz cinematográfica lateral, foco preciso',
  },
];

const FINN_SUGGESTIONS = [
  { label: 'Sugerir prompt', msg: 'Crie um prompt criativo para imagem de produto e-commerce com fundo minimalista' },
  { label: 'Dicas de copy', msg: 'Quais são as melhores práticas de copy para anúncios de alta conversão?' },
  { label: 'Melhorar criativo', msg: 'Como posso melhorar meus criativos de imagem para aumentar o CTR?' },
];

const FINN_DEMO_RESPONSES = [
  "Claro! Aqui vai uma sugestão de prompt:\n\n**\"Produto sobre superfície de mármore branco, luz natural lateral suave, fundo desfocado premium, sombra discreta — estúdio minimalista de catálogo\"**\n\nEste prompt gera imagens clean e profissionais. Quer ajustar o estilo ou adaptar para vídeo?",
  "Ótimas práticas para copy de alta conversão:\n\n1. **Produto em destaque** no primeiro frame\n2. **CTA direto** — verbos de ação (Compre, Garanta, Experimente)\n3. **Urgência real** quando aplicável (estoque limitado, oferta até X)\n4. **Proporção 4:5** performam melhor no Meta Feed\n\nQuer que eu gere copy específica para seu produto?",
  "Para aumentar o CTR dos seus criativos:\n\n• Teste **3-4 variações** de proporção (1:1, 4:5, 9:16)\n• Use **contraste alto** e fundo limpo\n• Inclua **texto legível** na imagem com Imagen 4\n• Prefira **fotos reais de produto** para e-commerce\n\nQuer experimentar algum desses formatos agora?",
  "Aqui estão algumas ideias para o seu briefing:\n\n**Headline:** \"[Produto] que transforma a sua rotina\"\n**Subtítulo:** \"Qualidade premium, entrega em 24h\"\n**CTA:** \"Garanta o seu →\"\n\nPosso gerar variações ou adaptar para um tom diferente. Qual é o objetivo principal — venda direta ou awareness?",
];

const PROMPT_IMPROVE_SUFFIXES = [
  ', iluminação dramática, câmera de médio formato, 8k',
  ', composição simétrica, profundidade de campo rasa, cores neutras',
  ', estúdio profissional, sombras suaves, gradiente de fundo',
  ', fotorrealismo premium, detalhes nítidos, relação áurea',
];

const SEED_ASSETS: Asset[] = [
  { id: 'a1', kind: 'image', state: 'done', prompt: 'Tênis esportivo flutuando, fundo gradiente, luz dramática', model: 'Nano Banana 2', ratio: '1:1', tone: 0.1, cost: 12 },
  { id: 'a2', kind: 'image', state: 'done', prompt: 'Banner promocional 30% OFF, tipografia bold, fundo escuro', model: 'Imagen 4', ratio: '4:5', tone: 0.45, cost: 18 },
  { id: 'a3', kind: 'video', state: 'done', prompt: 'Câmera orbitando relógio de luxo, luz cinematográfica', model: 'Motion 2.0', ratio: '9:16', tone: 0.7, cost: 40 },
  { id: 'a4', kind: 'image', state: 'done', prompt: 'Café artesanal sobre mármore, vapor sutil, manhã clara', model: 'Nano Banana Pro', ratio: '1:1', tone: 0.9, cost: 28 },
  { id: 'a5', kind: 'image', state: 'done', prompt: 'Perfume de luxo com reflexo em superfície espelhada', model: 'Imagen 4', ratio: '4:5', tone: 0.3, cost: 18 },
  { id: 'a6', kind: 'video', state: 'done', prompt: 'Produto tech revelado por luz que varre a cena', model: 'Veo 3.1', ratio: '16:9', tone: 0.6, cost: 140 },
];

/* ───────────────────────────────────────────────────────
   Utilities
   ─────────────────────────────────────────────────────── */
const cn = (...c: Array<string | false | undefined | null>) => c.filter(Boolean).join(' ');

/* ───────────────────────────────────────────────────────
   API integration layer
   Maps the studio's ratios to the backend AiCreativeFormat and
   wraps generation. Real backend failures are surfaced as failed
   cards; local placeholders are restricted to explicit demo/no-company
   mode so production cannot show false-positive success.
   ─────────────────────────────────────────────────────── */
function ratioToFormat(ratio: string): AiCreativeFormat {
  if (ratio === '16:9') return 'landscape';
  if (ratio === '9:16' || ratio === '4:5') return 'story';
  return 'square';
}

function formatToRatio(format?: string): string {
  if (format === 'landscape') return '16:9';
  if (format === 'story') return '9:16';
  return '1:1';
}

function studioPlacementForRatio(ratio: string) {
  if (ratio === '16:9') return 'google_display_landscape' as const;
  if (ratio === '9:16') return 'meta_story' as const;
  if (ratio === '4:5') return 'instagram_feed' as const;
  return 'meta_feed' as const;
}

function studioProviderForModel(model: ModelOption): 'google' | 'leonardo' {
  return model.provider.toLowerCase().includes('google') ? 'google' : 'leonardo';
}

function studioImageModelId(model: ModelOption): string | undefined {
  if (model.id === 'nano-banana-2') return 'gemini-3.1-flash-image';
  if (model.id === 'nano-banana-pro') return 'gemini-3-pro-image';
  if (model.id === 'nano-banana') return 'gemini-2.5-flash-image';
  if (model.id === 'imagen-4') return 'imagen-4.0-generate-001';
  return undefined;
}

function studioVideoModelId(model: ModelOption): string | undefined {
  if (model.id === 'veo-3-lite') return 'veo-3.1-lite-generate-preview';
  if (model.id === 'veo-3-fast') return 'veo-3.1-fast-generate-preview';
  if (model.id === 'veo-3') return 'veo-3.1-generate-preview';
  if (model.id === 'motion-2') return 'MOTION2';
  return undefined;
}

function studioVideoQualityForModel(model: ModelOption): 'standard' | 'high' {
  if (model.id === 'veo-3') return 'high';
  return 'standard';
}

function studioImageQualityForModel(model: ModelOption): 'standard' | 'high' {
  if (model.id === 'nano-banana-pro' || model.id === 'imagen-4') return 'high';
  return 'standard';
}

async function getStudioGoogleCostConfirmation(
  output: AssetKind,
  ratio: string,
  model: ModelOption,
  operation: 'generate' | 'improve_image' | 'animate_image' = 'generate',
): Promise<AiMediaCostConfirmation | undefined> {
  const provider = studioProviderForModel(model);
  if (provider !== 'google') return undefined;

  const imageModelId = output === 'image' ? studioImageModelId(model) : undefined;
  const videoModelId = output === 'video' ? studioVideoModelId(model) : undefined;

  try {
    const quote = await aiStudioAPI.getMediaQuote({
      operation,
      output,
      format: ratioToFormat(ratio),
      provider,
      imageProvider: output === 'image' ? provider : undefined,
      videoProvider: output === 'video' ? provider : undefined,
      imageModelId,
      videoModelId,
      imageQuality: output === 'image' ? studioImageQualityForModel(model) : undefined,
      videoQuality: output === 'video' ? studioVideoQualityForModel(model) : undefined,
    });
    const item = output === 'image' ? quote.image : quote.video;
    if (!quote.success || !quote.quoteId || !item || item.provider !== 'google') return undefined;
    return {
      accepted: true,
      provider: 'google',
      feature: item.feature,
      estimatedUsd: item.estimatedUsd,
      quoteId: quote.quoteId,
    };
  } catch {
    return undefined;
  }
}

interface StudioGenerationCostPreview {
  credits: number;
  estimatedBrl?: number;
  provider?: string;
  model?: string;
  blocked?: boolean;
  blockReason?: string;
  allowed?: boolean;
  upgradeMessage?: string;
  planRemaining?: number;
  addonCreditsRemaining?: number;
  dedicatedCreditsRemaining?: number;
  studioCreditsRequired?: number;
  studioCreditsRemaining?: number;
  costConfirmation?: AiMediaCostConfirmation;
}

async function getStudioGenerationCostPreview(
  output: AssetKind,
  ratio: string,
  model: ModelOption,
  iterations: number,
  operation: 'generate' | 'improve_image' | 'animate_image' = 'generate',
): Promise<StudioGenerationCostPreview | null> {
  const provider = studioProviderForModel(model);
  const quote = await aiStudioAPI.getMediaQuote({
    operation,
    output,
    format: ratioToFormat(ratio),
    provider,
    imageProvider: output === 'image' ? provider : undefined,
    videoProvider: output === 'video' ? provider : undefined,
    imageModelId: output === 'image' ? studioImageModelId(model) : undefined,
    videoModelId: output === 'video' ? studioVideoModelId(model) : undefined,
    imageIterations: output === 'image' ? iterations : undefined,
    videoIterations: output === 'video' ? iterations : undefined,
    imageQuality: output === 'image' ? studioImageQualityForModel(model) : undefined,
    videoQuality: output === 'video' ? studioVideoQualityForModel(model) : undefined,
  });
  const item = output === 'image' ? quote.image : quote.video;
  const usage = output === 'image' ? quote.usage?.image : quote.usage?.video;
  if (!quote.success || !item) return null;
  const credits = Math.max(0, Math.round(item.commercial?.credits ?? item.credits ?? model.cost * iterations));
  return {
    credits,
    estimatedBrl: item.commercial?.brl ?? item.estimatedBrl,
    provider: item.provider,
    model: item.modelLabel || item.model,
    blocked: item.blocked,
    blockReason: item.blockReason,
    allowed: usage?.allowed,
    upgradeMessage: usage?.upgradeMessage,
    planRemaining: usage?.planRemaining,
    addonCreditsRemaining: usage?.addonCreditsRemaining,
    dedicatedCreditsRemaining: usage?.dedicatedCreditsRemaining,
    studioCreditsRequired: usage?.studioCreditsRequired,
    studioCreditsRemaining: usage?.studioCreditsRemaining,
    costConfirmation: item.costConfirmation,
  };
}

function buildStudioBillingDetail(cost: number, walletBalance: number, preview: StudioGenerationCostPreview | null): string {
  const coverage: string[] = [];
  if ((preview?.planRemaining ?? 0) > 0) coverage.push('franquia/plano');
  if ((preview?.dedicatedCreditsRemaining ?? 0) > 0) coverage.push('creditos dedicados');
  if ((preview?.addonCreditsRemaining ?? 0) > 0) coverage.push('creditos adicionais');

  const coverageText = coverage.length
    ? ` · cobertura possivel: ${coverage.join(', ')}`
    : '';

  return [
    `Custo estimado ${cost.toLocaleString('pt-BR')} FNC`,
    `saldo FNC disponivel ${walletBalance.toLocaleString('pt-BR')}`,
    `baixa final registrada no ledger${coverageText}`,
  ].join(' · ');
}

function shouldRequireVideoReference(prompt: string): boolean {
  const normalized = normalizeStudioText(prompt);
  if (!normalized) return false;
  return /\b(?:produto|marca|logo|branded|empresa|finnextho|caneca|garrafa|tenis|camiseta|perfume|relogio|embalagem|rotulo|catalogo|ecommerce|loja|vitrine)\b/.test(normalized);
}

function buildVideoReferenceRequiredMessage(): string {
  return [
    'Para video de produto com qualidade, preciso de uma ancora visual antes de gastar creditos.',
    '',
    'O melhor fluxo e:',
    '1. anexe uma foto do produto ou selecione uma imagem ja gerada no Studio;',
    '2. depois peca o movimento do video;',
    '3. eu mantenho geometria, enquadramento e identidade sem inventar o objeto.',
    '',
    'Sem referencia, o provedor pode deformar o produto ou criar uma versao generica.',
  ].join('\n');
}

function buildStudioVideoPrompt(prompt: string, hasReference: boolean): string {
  return [
    prompt,
    'Video prompt anatomy: subject, action, scene, camera, motion, lighting, style, negative constraints.',
    'Video direction: single continuous product shot, stable object geometry, no morphing, no duplicated object, no melting, no extra parts, no sudden camera jump.',
    'Camera: slow subtle dolly or orbit, smooth motion, product remains readable and centered, premium commercial lighting.',
    hasReference
      ? 'Use the provided reference image as the mandatory visual anchor. Preserve the exact product shape, material, proportions, color, background palette and scene logic from the reference.'
      : 'If no reference is provided, use a simple generic object only and avoid brand/logo/text claims.',
    'Do not render written brand text or logo unless it is visible in a provided reference image.',
    'Negative prompt: no new decorative lines, no teal/blue rings, no extra graphics, no extra text, no invented labels, no hands, no people, no unrelated brands, no flicker, no glitch, no warped typography.',
  ].join('\n');
}

function hasActiveCompany(): boolean {
  if (typeof window === 'undefined') return false;
  const id = localStorage.getItem('activeCompanyId') || localStorage.getItem('currentCompanyId');
  if (id && id.trim()) return true;
  return window.location.pathname.startsWith('/business/');
}

interface GenResult {
  ok: boolean;
  url?: string;
  jobId?: string;     // video: needs polling
  demo?: boolean;     // resolved via local placeholder
  error?: string;
}

async function generateImageReal(
  prompt: string,
  ratio: string,
  model: ModelOption,
  referenceImages?: StudioReferenceImages,
): Promise<GenResult> {
  try {
    const costConfirmation = await getStudioGoogleCostConfirmation('image', ratio, model);
    const res = await aiStudioAPI.generateImage({
      prompt,
      format: ratioToFormat(ratio),
      goal: 'conversion',
      studioVersion: 'v2',
      placementId: studioPlacementForRatio(ratio),
      ctaId: 'learn_more',
      ctaTarget: { destinationUrl: 'https://finnextho.com' },
      provider: studioProviderForModel(model),
      imageModelId: studioImageModelId(model),
      imageQuality: studioImageQualityForModel(model),
      referenceImages,
      costConfirmation,
    });
    if (res.success && res.imageUrl) return { ok: true, url: res.imageUrl };
    return { ok: false, error: res.message || 'Falha na geração' };
  } catch {
    return { ok: false, error: 'network' };
  }
}

async function mediaUrlToDataUrl(url: string): Promise<string> {
  if (url.startsWith('data:image/')) return url;
  const response = await fetch(url);
  if (!response.ok) throw new Error('image_fetch_failed');
  const blob = await response.blob();
  return new Promise((resolve, reject) => {
    const reader = new FileReader();
    reader.onload = () => {
      if (typeof reader.result === 'string') resolve(reader.result);
      else reject(new Error('image_read_failed'));
    };
    reader.onerror = () => reject(new Error('image_read_failed'));
    reader.readAsDataURL(blob);
  });
}

async function buildStudioReferenceImages(refs: RefImage[]): Promise<StudioReferenceImages> {
  const usable = refs.slice(0, 4);
  const converted = await Promise.all(
    usable.map(async (ref, index) => {
      const dataUrl = ref.file
        ? await new Promise<string>((resolve, reject) => {
            const reader = new FileReader();
            reader.onload = () => {
              if (typeof reader.result === 'string') resolve(reader.result);
              else reject(new Error('image_read_failed'));
            };
            reader.onerror = () => reject(new Error('image_read_failed'));
            reader.readAsDataURL(ref.file as File);
          })
        : await mediaUrlToDataUrl(ref.url);
      const role: StudioReferenceImages[number]['role'] = /(?:logo|marca|brand)/i.test(ref.name)
        ? 'logo'
        : index === 0
          ? 'product'
          : 'inspiration';
      return {
        role,
        fileName: ref.name,
        mimeType: ref.mimeType || ref.file?.type,
        dataUrl,
      };
    }),
  );
  return converted.filter((ref) => Boolean(ref.dataUrl));
}

const buildReferencePreservationNote = (count: number): string => (
  count > 0
    ? [
        'Use as imagens anexadas como referencia visual obrigatoria.',
        'Preserve quantidade de itens, silhueta, proporcoes, materiais, cores dominantes, logos visiveis e posicao relativa dos produtos.',
        'Melhore apenas cenario, luz, composicao e acabamento premium; nao substitua os produtos por modelos, cores ou marcas diferentes.',
      ].join(' ')
    : ''
);

const resolveFinnRequestedCount = (text: string, fallback: number): number => {
  const normalized = normalizeStudioText(text);
  const explicitNumeric = normalized.match(/\b([1-4])\s*(?:x|imagem|imagens|criativo|criativos|variacao|variacoes|variação|variações)\b/);
  if (explicitNumeric?.[1]) {
    const requested = Number(explicitNumeric[1]);
    if (requested <= 1) return 1;
    if (requested <= 2) return 2;
    return 4;
  }

  if (/\b(?:uma|um|1)\s+(?:imagem|criativo|arte|peca|peça|post)\b/.test(normalized)) return 1;
  if (/\b(?:duas|dois|2)\s+(?:imagens|criativos|artes|pecas|peças|posts)\b/.test(normalized)) return 2;
  if (/\b(?:quatro|4)\s+(?:imagens|criativos|artes|pecas|peças|posts)\b/.test(normalized)) return 4;

  const costGuard = /\b(?:barato|barata|simples|teste|drill|rapido|rápido|economico|econômico|baixo custo|sem gastar|gastar pouco|nao gastar|não gastar)\b/.test(normalized);
  return costGuard ? 1 : fallback;
};

async function improveImageReal(
  sourceUrl: string,
  prompt: string,
  ratio: string,
  model: ModelOption,
  referenceImages?: StudioReferenceImages,
): Promise<GenResult> {
  try {
    const imageDataUrl = await mediaUrlToDataUrl(sourceUrl);
    const costConfirmation = await getStudioGoogleCostConfirmation('image', ratio, model, 'improve_image');
    const res = await aiStudioAPI.improveImage({
      imageDataUrl,
      prompt,
      format: ratioToFormat(ratio),
      goal: 'conversion',
      studioVersion: 'v2',
      placementId: studioPlacementForRatio(ratio),
      ctaId: 'learn_more',
      ctaTarget: { destinationUrl: 'https://finnextho.com' },
      provider: studioProviderForModel(model),
      imageProvider: studioProviderForModel(model),
      imageModelId: studioImageModelId(model),
      imageQuality: studioImageQualityForModel(model),
      referenceImages,
      costConfirmation,
    });
    if (res.success && res.imageUrl) return { ok: true, url: res.imageUrl };
    return { ok: false, error: res.message || res.error || 'Falha na edicao' };
  } catch {
    return { ok: false, error: 'network' };
  }
}

async function generateVideoReal(
  prompt: string,
  ratio: string,
  model: ModelOption,
  referenceImages?: StudioReferenceImages,
): Promise<GenResult> {
  try {
    const costConfirmation = await getStudioGoogleCostConfirmation('video', ratio, model);
    const primaryReference = referenceImages?.find((ref) => ref.role === 'product') || referenceImages?.[0];
    const res = await aiStudioAPI.generateVideo({
      prompt,
      format: ratioToFormat(ratio),
      goal: 'conversion',
      studioVersion: 'v2',
      placementId: studioPlacementForRatio(ratio),
      ctaId: 'learn_more',
      ctaTarget: { destinationUrl: 'https://finnextho.com' },
      provider: studioProviderForModel(model),
      videoModelId: studioVideoModelId(model),
      videoQuality: studioVideoQualityForModel(model),
      imageDataUrl: primaryReference?.dataUrl,
      referenceImages,
      costConfirmation,
    });
    if (res.success && res.jobId) return { ok: true, jobId: res.jobId };
    return { ok: false, error: res.message || 'Falha na geração' };
  } catch {
    return { ok: false, error: 'network' };
  }
}

// Download a media asset (real URL → triggers browser download; demo → toast).
const compactStudioTitle = (prompt: string, kind: AssetKind): string => {
  const clean = String(prompt || '').replace(/\s+/g, ' ').trim();
  const prefix = kind === 'video' ? 'Video Studio' : 'Imagem Studio';
  if (!clean) return prefix;
  return `${prefix}: ${clean.slice(0, 72)}${clean.length > 72 ? '...' : ''}`;
};

const cleanStudioPublicPrompt = (prompt: string): string => {
  const raw = String(prompt || '').trim();
  if (!raw) return '';

  const surgicalMatch = raw.match(/Ajuste cirurgico solicitado:\s*([\s\S]+)/i);
  if (surgicalMatch?.[1]) return surgicalMatch[1].replace(/\s+/g, ' ').trim();

  return raw
    .split(/\n+/)
    .filter((line) => {
      const normalized = normalizeStudioText(line);
      return (
        !normalized.startsWith('criativo base no studio:') &&
        !normalized.startsWith('identificador do canvas:') &&
        !normalized.startsWith('identificador da galeria:')
      );
    })
    .join(' ')
    .replace(/\s+/g, ' ')
    .trim();
};

async function persistGeneratedCreative(params: {
  kind: AssetKind;
  prompt: string;
  ratio: string;
  url: string;
  model: ModelOption;
  durationMs: number;
}): Promise<string | undefined> {
  try {
    const saved = await growthAPI.saveCreative({
      type: params.kind,
      format: ratioToFormat(params.ratio),
      goal: 'conversion',
      title: compactStudioTitle(params.prompt, params.kind),
      imageUrl: params.kind === 'image' ? params.url : undefined,
      videoUrl: params.kind === 'video' ? params.url : undefined,
      aiPrompt: params.prompt,
      aiProvider: params.model.provider,
      generationDuration: Math.max(0, Math.round(params.durationMs / 1000)),
      tags: ['ai-studio', 'studio-v2', params.model.name, params.ratio],
    });
    return saved?._id;
  } catch (error) {
    console.warn('[AI Studio] Creative generated but not persisted to gallery', error);
    toast.error('Criativo gerado, mas nao foi salvo na galeria. Verifique limite ou permissao.');
    return undefined;
  }
}

function persistedCreativeToStudioAsset(asset: PersistedCreativeAsset, index: number): Asset | null {
  if (asset.type !== 'image' && asset.type !== 'video') return null;
  const url = asset.type === 'image' ? asset.imageUrl : asset.videoUrl;
  if (!url) return null;
  const tags = Array.isArray(asset.tags) ? asset.tags : [];
  return {
    id: `persisted-${asset._id}`,
    persistedId: asset._id,
    kind: asset.type,
    state: 'done',
    prompt: asset.aiPrompt || asset.title,
    model: asset.aiProvider || 'AI Studio',
    ratio: formatToRatio(asset.format),
    tone: ((index % 10) + 1) / 10,
    progress: 100,
    cost: 0,
    url,
    tags,
    fav: tags.includes(STUDIO_FAVORITE_TAG),
  };
}

function assetToStudioFinnRef(asset: Asset): StudioFinnAssetRef {
  return {
    assetId: asset.id,
    persistedId: asset.persistedId,
    kind: asset.kind,
    prompt: asset.prompt,
    model: asset.model,
    ratio: asset.ratio,
    url: asset.url,
    state: asset.state,
    sourceAssetId: asset.sourceAssetId,
    sourcePersistedId: asset.sourcePersistedId,
  };
}

function normalizeStudioFinnAssetRef(value: unknown): StudioFinnAssetRef | null {
  if (!value || typeof value !== 'object') return null;
  const record = value as Record<string, unknown>;
  const kind = record.kind === 'image' || record.kind === 'video' ? record.kind : null;
  const assetId = typeof record.assetId === 'string' ? record.assetId : '';
  const prompt = typeof record.prompt === 'string' ? record.prompt : '';
  if (!kind || !assetId || !prompt) return null;
  const state = record.state === 'generating' || record.state === 'failed' || record.state === 'done'
    ? record.state
    : record.url
      ? 'done'
      : 'failed';
  return {
    assetId,
    persistedId: typeof record.persistedId === 'string' ? record.persistedId : undefined,
    kind,
    prompt,
    model: typeof record.model === 'string' ? record.model : 'AI Studio',
    ratio: typeof record.ratio === 'string' ? record.ratio : '1:1',
    url: typeof record.url === 'string' ? record.url : undefined,
    state,
    sourceAssetId: typeof record.sourceAssetId === 'string' ? record.sourceAssetId : undefined,
    sourcePersistedId: typeof record.sourcePersistedId === 'string' ? record.sourcePersistedId : undefined,
  };
}

function stripAssetRefsFromMessages(messages: ChatMsg[], asset: Asset): ChatMsg[] {
  return messages.map((message) => {
    if (!message.assetRefs?.length) return message;
    const refs = message.assetRefs.filter((ref) => {
      if (ref.assetId === asset.id) return false;
      if (asset.persistedId && ref.persistedId === asset.persistedId) return false;
      if (asset.url && ref.url === asset.url) return false;
      return true;
    });
    return refs.length ? { ...message, assetRefs: refs } : { ...message, assetRefs: undefined };
  });
}

function isSameStudioAsset(asset: Asset, target: Asset): boolean {
  if (asset.id === target.id) return true;
  if (target.persistedId && asset.persistedId === target.persistedId) return true;
  if (target.url && asset.url === target.url) return true;
  return false;
}

function downloadAsset(asset: Asset) {
  if (!asset.url) {
    toast.error('Este criativo ainda nao possui midia real para download.');
    return;
  }
  const a = document.createElement('a');
  a.href = asset.url;
  a.download = `finn-studio-${asset.id}.${asset.kind === 'video' ? 'mp4' : 'png'}`;
  a.target = '_blank';
  a.rel = 'noopener';
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
  toast.success('Download iniciado');
}

// Poll a video job until it completes (or fails / times out).
async function pollVideo(jobId: string, signal?: AbortSignal): Promise<GenResult> {
  const MAX_TRIES = 40;          // ~2 min at 3s intervals
  const INTERVAL = 3000;
  for (let i = 0; i < MAX_TRIES; i++) {
    if (signal?.aborted) return { ok: false, error: 'aborted' };
    try {
      const s = await aiStudioAPI.getVideoStatus(jobId, { signal });
      if (s.status === 'completed' && s.videoUrl) return { ok: true, url: s.videoUrl };
      if (s.status === 'failed' || s.status === 'expired') return { ok: false, error: s.status };
    } catch {
      return { ok: false, error: 'network' };
    }
    await new Promise((r) => setTimeout(r, INTERVAL));
  }
  return { ok: false, error: 'timeout' };
}

/* ───────────────────────────────────────────────────────
   Finn prompt pipeline
   Takes the user's loose / typo-ridden description and rewrites it
   into an assertive, generation-ready prompt. This is the core of the
   "conversational creation" flow: the refined text is what gets sent
   to the image / video API — not the raw input.
   ─────────────────────────────────────────────────────── */
interface RefineResult { prompt: string; refined: boolean; source: 'finn' | 'local' }

// Local heuristic refiner — used in demo mode and as a graceful fallback.
function refinePromptLocally(text: string, kind: AssetKind, style?: string): RefineResult {
  const base = text.trim().replace(/\s+/g, ' ');
  const cap = base ? base.charAt(0).toUpperCase() + base.slice(1) : base;
  const styleHint = style && style !== 'Fotográfico' ? `, estilo ${style.toLowerCase()}` : '';
  const tail = kind === 'video'
    ? `${styleHint}, movimento de câmera cinematográfico suave, iluminação profissional, foco nítido no produto, transição fluida, 4k`
    : `${styleHint}, composição profissional equilibrada, iluminação de estúdio, fundo limpo premium, fotorrealismo, sombras suaves, detalhes nítidos, 8k`;
  return { prompt: `${cap}${tail}`, refined: true, source: 'local' };
}

// Builds the human-readable "interpretation" reasoning shown in the worklog.
function buildInterpretation(text: string, kind: AssetKind): string {
  const tipo = kind === 'video' ? 'um vídeo' : 'uma imagem';
  const clean = text.trim().replace(/\s+/g, ' ');
  return `Você quer ${tipo}: "${clean}".\nIdentifiquei o objeto principal, o contexto e o objetivo. Vou estruturar um prompt claro — com enquadramento, iluminação e estilo — para a IA entender exatamente sua intenção e evitar gerações desnecessárias.`;
}

function normalizeStudioText(text: string): string {
  return text
    .normalize('NFD')
    .replace(/[\u0300-\u036f]/g, '')
    .toLowerCase()
    .replace(/\s+/g, ' ')
    .trim();
}

function isStudioGenerationConfirmation(text: string): boolean {
  const normalized = normalizeStudioText(text);
  return /\b(gerar agora|pode gerar|manda gerar|executar|confirmo|confirmar|aprovado|aprovei|seguir com a geracao)\b/.test(normalized);
}

function getStudioIntentSignals(text: string, kind: AssetKind) {
  const normalized = normalizeStudioText(text);
  const greetingOnly = /^(oi|ola|bom dia|boa tarde|boa noite|e ai|fala|hey|hello|hi)[!.?\s]*$/i.test(normalized);
  const asksForHelp =
    /\b(como|qual|quais|porque|por que|me explica|explica|duvida|dica|dicas|ajuda|resumo|relatorio|analise|estrategia|copy|roteiro)\b/.test(
      normalized,
    );
  const explicitGeneration =
    /\b(gerar|gera|criar|cria|fazer|faca|produzir|renderizar|montar|desenhar|transformar|melhorar|melhora|ajustar|ajusta|alterar|trocar|mudar|refinar|continuar|continua)\b/.test(
      normalized,
    );
  const visualOutput =
    /\b(imagem|foto|criativo|banner|anuncio|post|story|feed|carrossel|arte|visual|mockup|produto|catalogo|thumb|thumbnail|capa)\b/.test(
      normalized,
    );
  const videoOutput = /\b(video|reels|reel|shorts|animacao|motion|cena|take|clipe)\b/.test(
    normalized,
  );
  const visualBrief =
    /\b(fundo|cenario|luz|iluminacao|estudio|produto|tenis|camiseta|perfume|relogio|garrafa|embalagem|logo|marca|modelo|pessoa|mesa|praia|loja|vitrine|premium|bonito|minimalista|realista|fotografico)\b/.test(
      normalized,
    );

  return {
    normalized,
    greetingOnly,
    asksForHelp,
    explicitGeneration,
    visualOutput,
    videoOutput,
    visualBrief,
    wordCount: normalized ? normalized.split(' ').length : 0,
    hasCreationSubject: visualOutput || videoOutput || visualBrief || (kind === 'video' && videoOutput),
  };
}

function isStudioCreationBrief(text: string, kind: AssetKind): boolean {
  const signals = getStudioIntentSignals(text, kind);
  if (!signals.normalized || signals.greetingOnly) return false;
  return signals.hasCreationSubject && signals.wordCount >= 2;
}

function resolveStudioGenerationSourcePrompt(
  raw: string,
  kind: AssetKind,
  refinedPrompt: string,
  messages: ChatMsg[],
  sourceAsset?: Asset | null,
): string {
  const signals = getStudioIntentSignals(raw, kind);

  const previousBrief = [...messages]
    .reverse()
    .find(
      (message) =>
        message.role === 'user' &&
        !isStudioGenerationConfirmation(message.content) &&
        isStudioCreationBrief(message.content, kind),
    );

  if (isStudioGenerationConfirmation(raw)) {
    if (refinedPrompt.trim()) return refinedPrompt.trim();
    return previousBrief?.content.trim() || raw;
  }

  if (sourceAsset && kind === 'image' && isStudioImageEditIntent(raw)) {
    return [
      `Criativo base no Studio: ${sourceAsset.prompt}`,
      `Identificador do canvas: ${sourceAsset.id}`,
      sourceAsset.persistedId ? `Identificador da galeria: ${sourceAsset.persistedId}` : '',
      `Ajuste cirurgico solicitado: ${raw}`,
    ].filter(Boolean).join('\n');
  }

  const shortFollowUp = signals.explicitGeneration && signals.wordCount <= 7;
  if (shortFollowUp && (refinedPrompt.trim() || previousBrief?.content.trim())) {
    const base = refinedPrompt.trim() || previousBrief?.content.trim() || '';
    return `${base}\nAjuste solicitado no Studio: ${raw}`;
  }

  return raw;
}

function isStudioGenerationIntent(text: string, kind: AssetKind): boolean {
  const signals = getStudioIntentSignals(text, kind);
  if (!signals.normalized || signals.greetingOnly) return false;

  if (isStudioGenerationConfirmation(signals.normalized)) return true;
  if (signals.explicitGeneration && signals.hasCreationSubject) return true;
  if (kind === 'video' && (signals.videoOutput || (signals.explicitGeneration && !signals.asksForHelp))) return true;
  if (!signals.asksForHelp && signals.visualBrief && signals.wordCount >= 3) return true;

  return false;
}

function isStudioImageEditIntent(text: string): boolean {
  const normalized = normalizeStudioText(text);
  if (!normalized) return false;
  const negatesEditing = /\b(?:sem|nao)\s+(?:editar|edite|usar|use|utilizar|utilize|mexer|alterar|ajustar|modificar)\b/.test(
    normalized,
  );
  if (negatesEditing) return false;

  const hasEditVerb = /\b(?:ajust\w*|alter\w*|edit\w*|corrig\w*|melhor(?:ar|e|a|ando|ad[ao]s?)|remov\w*|remove\w*|tirar|apag\w*|cort\w*|recort\w*|trocar|mudar|substitu\w*|aument\w*|diminu\w*|limpar|refin\w*|retoc\w*)\b/.test(
    normalized,
  );
  const hasExistingAssetReference = /\b(?:essa|esse|esta|este|ultima|ultimo|mesma|mesmo|anterior|selecionad[ao]|\d+a?)\b/.test(
    normalized,
  );
  const hasVisualEditTarget = /\b(?:fundo|cor|logo|texto|marca|produto|objeto|pessoa|sombra|borda|enquadramento|recorte)\b/.test(
    normalized,
  );

  if (hasEditVerb) return true;
  return hasExistingAssetReference && hasVisualEditTarget;
}

function getStudioSourceAsset(assets: Asset[], selectedAssetId?: string | null): Asset | null {
  const selected = selectedAssetId
    ? assets.find((asset) => asset.id === selectedAssetId && asset.kind === 'image' && asset.state === 'done' && Boolean(asset.url))
    : null;
  if (selected) return selected;
  return assets.find((asset) => asset.kind === 'image' && asset.state === 'done' && Boolean(asset.url)) || null;
}

function describeStudioFinnAssetRefs(refs?: StudioFinnAssetRef[]): string {
  if (!refs?.length) return '';
  return refs.slice(0, 4).map((ref, index) => {
    const identity = [
      `assetId=${ref.assetId}`,
      ref.persistedId ? `galleryId=${ref.persistedId}` : '',
      ref.url ? 'temMidia=true' : 'temMidia=false',
      ref.sourcePersistedId ? `baseGalleryId=${ref.sourcePersistedId}` : '',
    ].filter(Boolean).join('; ');
    return `${index + 1}. ${ref.kind} ${ref.ratio} ${ref.model} - ${identity} - "${ref.prompt.slice(0, 120)}"`;
  }).join('\n');
}

function serializeStudioFinnMessages(messages: ChatMsg[]): ChatMsg[] {
  return messages
    .filter((message) => !message.streaming && message.content.trim())
    .slice(-STUDIO_FINN_HISTORY_LIMIT)
    .map((message) => ({
      id: message.id,
      role: message.role,
      content: message.content,
      createdAt: message.createdAt,
      assetRefs: Array.isArray(message.assetRefs)
        ? message.assetRefs.map(normalizeStudioFinnAssetRef).filter((ref): ref is StudioFinnAssetRef => Boolean(ref)).slice(0, 8)
        : undefined,
    }));
}

function readStudioFinnHistory(): ChatMsg[] {
  if (typeof window === 'undefined') return [];
  try {
    const raw = localStorage.getItem(STUDIO_FINN_HISTORY_KEY);
    if (!raw) return [];
    const parsed = JSON.parse(raw);
    if (!Array.isArray(parsed)) return [];
    return serializeStudioFinnMessages(
      parsed.filter((message): message is ChatMsg => (
        message &&
        (message.role === 'user' || message.role === 'assistant') &&
        typeof message.content === 'string'
      )),
    );
  } catch {
    return [];
  }
}

/* Conversation history — multiple saved Finn Studio chats. */
interface StudioFinnConversation {
  id: string;
  title: string;
  messages: ChatMsg[];
  updatedAt: number;
}
const STUDIO_FINN_CONVERSATIONS_KEY = 'studio-v2-finn-conversations';
const STUDIO_FINN_CONVERSATIONS_LIMIT = 30;

function deriveStudioFinnTitle(messages: ChatMsg[]): string {
  const firstUser = messages.find((m) => m.role === 'user' && m.content.trim());
  const raw = (firstUser?.content || 'Conversa').trim().replace(/\s+/g, ' ');
  return raw.length > 48 ? `${raw.slice(0, 48)}…` : raw;
}

function readStudioFinnConversations(): StudioFinnConversation[] {
  if (typeof window === 'undefined') return [];
  try {
    const raw = localStorage.getItem(STUDIO_FINN_CONVERSATIONS_KEY);
    if (!raw) return [];
    const parsed = JSON.parse(raw);
    if (!Array.isArray(parsed)) return [];
    return parsed
      .filter((c): c is StudioFinnConversation => c && typeof c.id === 'string' && Array.isArray(c.messages))
      .map((c) => ({ ...c, messages: serializeStudioFinnMessages(c.messages) }))
      .filter((c) => c.messages.length > 0)
      .slice(0, STUDIO_FINN_CONVERSATIONS_LIMIT);
  } catch {
    return [];
  }
}

function writeStudioFinnConversations(list: StudioFinnConversation[]) {
  try {
    if (list.length) localStorage.setItem(STUDIO_FINN_CONVERSATIONS_KEY, JSON.stringify(list.slice(0, STUDIO_FINN_CONVERSATIONS_LIMIT)));
    else localStorage.removeItem(STUDIO_FINN_CONVERSATIONS_KEY);
  } catch {
    /* ignore persistence errors */
  }
}

function buildStudioCanvasContext(assets: Asset[], refinedPrompt: string | null, selectedAssetId?: string | null): string {
  const recent = assets.slice(0, 8);
  const generating = assets.filter((asset) => asset.state === 'generating').length;
  const done = assets.filter((asset) => asset.state === 'done').length;
  const failed = assets.filter((asset) => asset.state === 'failed').length;
  const selected = selectedAssetId ? assets.find((asset) => asset.id === selectedAssetId) : null;
  const recentLines = recent.map((asset, index) => {
    const status = asset.state === 'done' ? 'pronto' : asset.state === 'failed' ? 'falhou' : 'gerando';
    const identity = [
      `assetId=${asset.id}`,
      asset.persistedId ? `galleryId=${asset.persistedId}` : '',
      asset.url ? 'temMidia=true' : 'temMidia=false',
    ].filter(Boolean).join('; ');
    return `${index + 1}. ${asset.kind} ${asset.ratio} ${asset.model} - ${status} - ${identity} - "${asset.prompt.slice(0, 120)}"`;
  });

  return [
    `Canvas atual: ${done} prontos, ${generating} gerando, ${failed} com falha.`,
    selected ? `Criativo selecionado para ajustes: assetId=${selected.id}; galleryId=${selected.persistedId || '-'}; tipo=${selected.kind}; formato=${selected.ratio}; prompt="${selected.prompt.slice(0, 180)}"; url=${selected.url || '-'}` : '',
    refinedPrompt ? `Ultimo prompt otimizado pelo Finn: ${refinedPrompt}` : '',
    recentLines.length ? `Criativos recentes:\n${recentLines.join('\n')}` : 'Ainda nao ha criativos recentes no canvas.',
  ].filter(Boolean).join('\n');
}

function buildStudioFinnChatPrompt(
  text: string,
  kind: AssetKind,
  ratio: string,
  modelName: string,
  canvasContext: string,
): string {
  return [
    'CANAL: finn_studio_chat',
    'Voce esta dentro do AI Studio da Finnextho.',
    'Este e um chat persistente especifico do Studio: use o historico da conversa e o contexto do canvas para continuar o raciocinio.',
    'Responda como assistente criativo do Studio, em portugues do Brasil, com foco em prompts, criativos, imagem, video, copy e campanhas.',
    'Converse normalmente quando o usuario fizer saudacao, pergunta, briefing, duvida, estrategia, copy ou pedido de orientacao.',
    'Nao gere imagem/video e nao diga que gastou creditos nesta resposta.',
    'Se o usuario quiser criar um ativo, entregue uma direcao criativa curta e diga que ele pode confirmar com "gerar agora".',
    'Se o usuario pedir para continuar, ajustar ou confirmar algo, use o historico anterior.',
    `Contexto atual: tipo=${kind}; formato=${ratio}; modelo=${modelName}.`,
    '',
    canvasContext,
    '',
    `Mensagem do usuario: ${text}`,
  ].join('\n');
}

function coerceStudioFinnText(value: unknown): string {
  if (typeof value === 'string') {
    const trimmed = value.trim();
    if (!trimmed) return '';
    if ((trimmed.startsWith('{') && trimmed.endsWith('}')) || (trimmed.startsWith('"') && trimmed.endsWith('"'))) {
      try {
        return coerceStudioFinnText(JSON.parse(trimmed));
      } catch {
        return trimmed;
      }
    }
    return trimmed;
  }

  if (!value || typeof value !== 'object') return '';
  const record = value as Record<string, unknown>;
  const candidates = [
    record.message,
    record.answer,
    record.response,
    record.content,
    record.text,
    record.delta,
    record.chunk,
    record.data,
  ];

  for (const candidate of candidates) {
    const text = coerceStudioFinnText(candidate);
    if (text) return text;
  }

  return '';
}

function decodeStudioFinnStreamBuffer(buffer: string): string {
  const trimmed = buffer.trim();
  if (!trimmed) return '';

  try {
    const text = coerceStudioFinnText(JSON.parse(trimmed));
    if (text) return text;
  } catch {
    /* partial JSON stream: try a best-effort message extraction below */
  }

  const messageMatch = trimmed.match(/"message"\s*:\s*"([\s\S]*)$/);
  if (messageMatch?.[1]) {
    const fragment = messageMatch[1]
      .replace(/"\s*,\s*"(?:suggestions|actions|source|metadata|ok|type|pages|cards|pageCapabilities)"[\s\S]*$/i, '')
      .replace(/"\s*[}\]]?\s*$/i, '')
      .replace(/\\n/g, '\n')
      .replace(/\\"/g, '"')
      .replace(/\\\\/g, '\\')
      .trim();
    if (fragment) return fragment;
  }

  return trimmed.startsWith('{') || trimmed.startsWith('[') ? '' : buffer;
}

// Refine via the real Finn/Leonardo prompt API, falling back to local.
async function refinePromptWithFinn(text: string, kind: AssetKind, demoMode: boolean, style?: string): Promise<RefineResult> {
  if (demoMode || !hasActiveCompany()) {
    await new Promise((res) => setTimeout(res, 650 + Math.random() * 500));
    return refinePromptLocally(text, kind, style);
  }
  try {
    const res = await aiStudioAPI.improvePrompt(text);
    if (res.success && res.improvedPrompt && res.improvedPrompt.trim()) {
      return { prompt: res.improvedPrompt.trim(), refined: true, source: 'finn' };
    }
  } catch {
    /* fall through to local */
  }
  return refinePromptLocally(text, kind, style);
}

/* ───────────────────────────────────────────────────────
   Asset surface (monochrome placeholder tile)
   ─────────────────────────────────────────────────────── */
// Exact CSS aspect-ratio per ratio id (the RATIOS table uses rounded display
// boxes, which left a black gap below covered media — use the true ratio here).
function ratioAspect(ratio: string): string {
  switch (ratio) {
    case '4:5': return '4 / 5';
    case '9:16': return '9 / 16';
    case '16:9': return '16 / 9';
    case '1:1':
    default: return '1 / 1';
  }
}

function AssetSurface({ tone, ratio, className }: { tone: number; ratio: string; className?: string }) {
  const angle = Math.round(120 + tone * 120);
  const l1 = 16 + Math.round(tone * 22);
  const l2 = 6 + Math.round(tone * 10);
  return (
    <div className={cn('relative w-full overflow-hidden', className)} style={{ aspectRatio: ratioAspect(ratio) }}>
      <div className="absolute inset-0" style={{ background: `linear-gradient(${angle}deg, hsl(240 6% ${l1}%), hsl(240 6% ${l2}%))` }} />
      <div className="absolute inset-0 opacity-[0.12] mix-blend-overlay" style={{ backgroundImage: 'radial-gradient(circle at 30% 20%, #fff 0, transparent 45%)' }} />
      <div className="absolute inset-0 ring-1 ring-inset ring-white/[0.06]" />
    </div>
  );
}

// Renders real generated media when available, else the placeholder tile.
function AssetMedia({ asset, className }: { asset: Asset; className?: string }) {
  if (asset.url && asset.kind === 'image') {
    return (
      <div className={cn('relative w-full overflow-hidden bg-zinc-100 dark:bg-black/40', className)} style={{ aspectRatio: ratioAspect(asset.ratio) }}>
        {/* eslint-disable-next-line @next/next/no-img-element */}
        <img src={asset.url} alt={asset.prompt} className="absolute inset-0 w-full h-full object-cover" loading="lazy" />
      </div>
    );
  }
  if (asset.url && asset.kind === 'video') {
    return (
      <div className={cn('relative w-full overflow-hidden bg-black', className)} style={{ aspectRatio: ratioAspect(asset.ratio) }}>
        <video src={asset.url} className="absolute inset-0 w-full h-full object-cover" muted loop playsInline autoPlay />
      </div>
    );
  }
  return <AssetSurface tone={asset.tone} ratio={asset.ratio} className={className} />;
}

/* ───────────────────────────────────────────────────────
   Left rail (collapsible, grouped)
   ─────────────────────────────────────────────────────── */
interface NavItem { id: SectionId; label: string; icon: LucideIcon }
interface NavGroup { group: string; items: NavItem[] }

const NAV_GROUPS: NavGroup[] = [
  { group: 'Estúdio', items: [
    { id: 'create', label: 'Criar', icon: Sparkles },
    { id: 'image', label: 'Image Lab', icon: ImageIcon },
    { id: 'video', label: 'Video Lab', icon: Video },
  ] },
  { group: 'Campanhas', items: [
    { id: 'factory', label: 'Ad Factory', icon: Zap },
  ] },
  { group: 'Acervo', items: [
    { id: 'library', label: 'Biblioteca', icon: FolderOpen },
    { id: 'templates', label: 'Templates', icon: LayoutGrid },
  ] },
  { group: 'Conta', items: [
    { id: 'brand', label: 'Brand Kit', icon: Building2 },
    { id: 'credits', label: 'Créditos', icon: CircleDollarSign },
  ] },
];

const ALL_NAV: NavItem[] = NAV_GROUPS.flatMap((g) => g.items);

function Rail({ section, setSection, credits, open, setOpen, onOpenPalette, mobile = false }: {
  section: SectionId;
  setSection: (s: SectionId) => void;
  credits: number;
  open: boolean;
  setOpen: (b: boolean) => void;
  onOpenPalette: () => void;
  mobile?: boolean;
}) {
  return (
    <motion.aside
      animate={{ width: mobile ? 256 : open ? 224 : 68 }}
      transition={{ type: 'spring', stiffness: 380, damping: 36 }}
      className={cn(
        'flex-shrink-0 border-r border-zinc-200 dark:border-white/[0.06] bg-white dark:bg-[#0b0b0d] flex flex-col overflow-hidden',
        mobile ? 'h-full' : 'hidden lg:flex',
      )}
    >
      {/* header: logo + collapse toggle */}
      <div className={cn('flex items-center pt-4 pb-3', open ? 'px-3.5 justify-between' : 'px-0 justify-center')}>
        <div className="flex items-center gap-2.5 min-w-0">
          <div className="w-9 h-9 rounded-xl bg-zinc-900 dark:bg-zinc-100 flex items-center justify-center shadow-sm flex-shrink-0">
            <Sparkles className="w-[18px] h-[18px] text-white dark:text-zinc-900" />
          </div>
          {open && (
            <div className="min-w-0">
              <p className="text-[13px] font-bold tracking-tight text-zinc-900 dark:text-zinc-100 leading-none" style={DISPLAY}>Studio</p>
              <p className="text-[9.5px] font-medium text-zinc-400 mt-0.5">Finn Business</p>
            </div>
          )}
        </div>
        {open && (
          <button
            onClick={() => setOpen(false)}
            title="Recolher"
            className="w-7 h-7 rounded-lg flex items-center justify-center text-zinc-400 hover:text-zinc-700 dark:hover:text-zinc-200 hover:bg-zinc-100 dark:hover:bg-white/[0.06] transition-colors flex-shrink-0"
          >
            <ChevronDown className="w-4 h-4 rotate-90" />
          </button>
        )}
      </div>

      {/* expand toggle when collapsed */}
      {!open && (
        <button
          onClick={() => setOpen(true)}
          title="Expandir"
          className="mx-auto mb-2 w-9 h-7 rounded-lg flex items-center justify-center text-zinc-400 hover:text-zinc-700 dark:hover:text-zinc-200 hover:bg-zinc-100 dark:hover:bg-white/[0.06] transition-colors"
        >
          <ChevronDown className="w-4 h-4 -rotate-90" />
        </button>
      )}

      {/* search / command trigger */}
      <div className={cn('mb-2', open ? 'px-3' : 'px-0 flex justify-center')}>
        <button
          onClick={onOpenPalette}
          title="Buscar (⌘K)"
          className={cn(
            'inline-flex items-center rounded-lg border border-zinc-200 dark:border-white/[0.08] bg-zinc-50 dark:bg-white/[0.03] hover:bg-zinc-100 dark:hover:bg-white/[0.06] transition-colors',
            open ? 'w-full h-8 px-2.5 gap-2' : 'w-9 h-9 justify-center',
          )}
        >
          <Search className="w-3.5 h-3.5 text-zinc-400 flex-shrink-0" />
          {open && (
            <>
              <span className="text-[12px] text-zinc-400 flex-1 text-left">Buscar…</span>
              <kbd className="text-[9px] font-semibold text-zinc-400 bg-white dark:bg-white/[0.06] border border-zinc-200 dark:border-white/[0.08] rounded px-1 py-0.5">⌘K</kbd>
            </>
          )}
        </button>
      </div>

      {/* nav */}
      <nav className="flex-1 overflow-y-auto px-2 pb-2 space-y-3">
        {NAV_GROUPS.map((g) => (
          <div key={g.group}>
            {open && <p className="px-2 mb-1 text-[9.5px] font-semibold uppercase tracking-wider text-zinc-400">{g.group}</p>}
            <div className="space-y-0.5">
              {g.items.map((n) => {
                const active = section === n.id;
                const Icon = n.icon;
                return (
                  <button
                    key={n.id}
                    onClick={() => setSection(n.id)}
                    title={n.label}
                    className={cn(
                      'group relative w-full flex items-center rounded-lg transition-colors',
                      open ? 'h-9 px-2.5 gap-2.5' : 'h-10 justify-center',
                    )}
                  >
                    {active && (
                      <motion.span
                        layoutId="rail-active"
                        className="absolute inset-0 rounded-lg bg-zinc-100 dark:bg-white/[0.07]"
                        transition={{ type: 'spring', stiffness: 500, damping: 38 }}
                      />
                    )}
                    <Icon className={cn('relative w-[18px] h-[18px] flex-shrink-0 transition-colors', active ? 'text-zinc-900 dark:text-zinc-100' : 'text-zinc-400 group-hover:text-zinc-600 dark:group-hover:text-zinc-300')} />
                    {open && (
                      <span className={cn('relative text-[12.5px] font-medium transition-colors truncate flex-1', active ? 'text-zinc-900 dark:text-zinc-100' : 'text-zinc-500 dark:text-zinc-400 group-hover:text-zinc-700 dark:group-hover:text-zinc-200')}>
                        {n.label}
                      </span>
                    )}
                  </button>
                );
              })}
            </div>
          </div>
        ))}
      </nav>

      {/* back to Business */}
      <div className={cn('border-t border-zinc-100 dark:border-white/[0.05]', open ? 'px-3 pt-3 pb-1' : 'py-2 flex justify-center')}>
        <Link
          href="/business/ads"
          title="Voltar ao Business"
          className={cn(
            'flex items-center rounded-lg transition-colors text-zinc-500 dark:text-zinc-400 hover:text-zinc-800 dark:hover:text-zinc-200 hover:bg-zinc-100 dark:hover:bg-white/[0.06]',
            open ? 'h-8 px-2 gap-2 w-full' : 'w-9 h-9 justify-center',
          )}
        >
          <ChevronDown className="w-3.5 h-3.5 rotate-90 flex-shrink-0" />
          {open && <span className="text-[11.5px] font-medium">Voltar ao Business</span>}
        </Link>
      </div>

      {/* credits footer */}
      <div className={cn('border-t border-zinc-100 dark:border-white/[0.05]', open ? 'p-3' : 'py-3 flex justify-center')}>
        {open ? (
          <button
            onClick={() => setSection('credits')}
            className="w-full p-2.5 rounded-xl bg-zinc-50 dark:bg-white/[0.03] border border-zinc-200 dark:border-white/[0.06] hover:border-zinc-300 dark:hover:border-white/[0.12] transition-colors text-left"
          >
            <div className="flex items-center justify-between mb-1">
              <span className="text-[10px] font-semibold uppercase tracking-wider text-zinc-400">Saldo FNC</span>
              <CircleDollarSign className="w-3.5 h-3.5 text-zinc-400" />
            </div>
            <p className="text-[18px] font-bold tabular-nums text-zinc-900 dark:text-zinc-100 leading-none" style={DISPLAY}>{credits.toLocaleString('pt-BR')}</p>
          </button>
        ) : (
          <button
            onClick={() => setSection('credits')}
            title={`${credits} FNC`}
            className="w-11 h-11 rounded-xl bg-zinc-50 dark:bg-white/[0.04] border border-zinc-200 dark:border-white/[0.06] flex flex-col items-center justify-center hover:border-zinc-300 dark:hover:border-white/[0.12] transition-colors"
          >
            <CircleDollarSign className="w-4 h-4 text-zinc-500 dark:text-zinc-400" />
            <span className="text-[9px] font-bold tabular-nums text-zinc-700 dark:text-zinc-200 mt-0.5 leading-none">{credits > 999 ? `${(credits / 1000).toFixed(1)}k` : credits}</span>
          </button>
        )}
      </div>
    </motion.aside>
  );
}

/* ───────────────────────────────────────────────────────
   Model picker dropdown (search + grouped by provider + tags)
   ─────────────────────────────────────────────────────── */
const SPEED_META: Record<ModelOption['speed'], { label: string; icon: LucideIcon; color: string }> = {
  fast: { label: 'Rápido', icon: Zap, color: 'text-emerald-600 dark:text-emerald-400 bg-emerald-50 dark:bg-emerald-500/10' },
  balanced: { label: 'Equilibrado', icon: Gauge, color: 'text-sky-600 dark:text-sky-400 bg-sky-50 dark:bg-sky-500/10' },
  quality: { label: 'Qualidade', icon: Sparkle, color: 'text-violet-600 dark:text-violet-400 bg-violet-50 dark:bg-violet-500/10' },
};

const PROVIDER_DOT: Record<string, string> = {
  Google: 'bg-blue-500',
  Leonardo: 'bg-violet-500',
};

function ModelPicker({ value, onChange, kind }: { value: ModelOption; onChange: (m: ModelOption) => void; kind: AssetKind }) {
  const [open, setOpen] = useState(false);
  const [q, setQ] = useState('');

  const grouped = useMemo(() => {
    const list = MODELS.filter((m) => m.kind === kind && (
      !q.trim() ||
      m.name.toLowerCase().includes(q.toLowerCase()) ||
      m.provider.toLowerCase().includes(q.toLowerCase()) ||
      m.tags.some((t) => t.toLowerCase().includes(q.toLowerCase()))
    ));
    const byProvider = new Map<string, ModelOption[]>();
    list.forEach((m) => {
      if (!byProvider.has(m.provider)) byProvider.set(m.provider, []);
      byProvider.get(m.provider)!.push(m);
    });
    return Array.from(byProvider.entries());
  }, [kind, q]);

  return (
    <div className="relative">
      <button
        onClick={() => { setOpen((o) => !o); setQ(''); }}
        className="h-8 pl-2 pr-2.5 inline-flex items-center gap-1.5 rounded-lg border border-zinc-200 dark:border-white/[0.08] bg-white dark:bg-white/[0.03] hover:bg-zinc-50 dark:hover:bg-white/[0.06] transition-colors"
      >
        <span className="text-[13px] leading-none">{value.badge}</span>
        <span className="text-[12px] font-medium text-zinc-800 dark:text-zinc-200 max-w-[90px] truncate">{value.name}</span>
        <ChevronDown className={cn('w-3 h-3 text-zinc-400 transition-transform flex-shrink-0', open && 'rotate-180')} />
      </button>

      <AnimatePresence>
        {open && (
          <>
            <div className="fixed inset-0 z-30" onClick={() => setOpen(false)} />
            <motion.div
              initial={{ opacity: 0, y: 6, scale: 0.98 }}
              animate={{ opacity: 1, y: 0, scale: 1 }}
              exit={{ opacity: 0, y: 6, scale: 0.98 }}
              transition={{ duration: 0.14 }}
              className="absolute z-40 bottom-full mb-2 left-0 w-[340px] rounded-2xl border border-zinc-200 dark:border-white/[0.08] bg-white dark:bg-[#141417] shadow-xl shadow-zinc-900/10 dark:shadow-black/40 overflow-hidden"
            >
              {/* search */}
              <div className="p-2 border-b border-zinc-100 dark:border-white/[0.06]">
                <div className="relative">
                  <Search className="absolute left-2.5 top-1/2 -translate-y-1/2 w-3.5 h-3.5 text-zinc-400 pointer-events-none" />
                  <input
                    autoFocus
                    value={q}
                    onChange={(e) => setQ(e.target.value)}
                    placeholder={`Buscar modelo de ${kind === 'image' ? 'imagem' : 'vídeo'}…`}
                    className="w-full h-8 pl-8 pr-3 rounded-lg bg-zinc-50 dark:bg-white/[0.03] border border-zinc-200 dark:border-white/[0.06] text-[12px] text-zinc-700 dark:text-zinc-200 placeholder-zinc-400 focus:outline-none focus:border-zinc-300 dark:focus:border-white/[0.14]"
                  />
                </div>
              </div>

              <div className="max-h-[340px] overflow-y-auto p-1.5">
                {grouped.length === 0 && (
                  <p className="px-2.5 py-4 text-[12px] text-zinc-400 text-center">Nenhum modelo encontrado</p>
                )}
                {grouped.map(([provider, models]) => (
                  <div key={provider} className="mb-1">
                    <p className="px-2.5 pt-1.5 pb-1 text-[9.5px] font-semibold uppercase tracking-wider text-zinc-400 flex items-center gap-1.5">
                      <span className={cn('w-1.5 h-1.5 rounded-full flex-shrink-0', PROVIDER_DOT[provider] ?? 'bg-zinc-400')} />
                      {provider}
                    </p>
                    {models.map((m) => {
                      const active = m.id === value.id;
                      const Speed = SPEED_META[m.speed].icon;
                      return (
                        <button
                          key={m.id}
                          onClick={() => { onChange(m); setOpen(false); }}
                          className={cn('w-full flex items-start gap-2.5 px-2.5 py-2 rounded-xl text-left transition-colors', active ? 'bg-zinc-100 dark:bg-white/[0.07]' : 'hover:bg-zinc-50 dark:hover:bg-white/[0.04]')}
                        >
                          <span className="w-8 h-8 rounded-lg bg-zinc-100 dark:bg-white/[0.06] flex items-center justify-center text-[15px] flex-shrink-0 mt-0.5">{m.badge}</span>
                          <div className="min-w-0 flex-1">
                            <div className="flex items-center gap-1.5 flex-wrap">
                              <span className="text-[12.5px] font-semibold text-zinc-900 dark:text-zinc-100">{m.name}</span>
                              {m.recommended && (
                                <span className="px-1.5 h-[15px] inline-flex items-center rounded-full bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-[8.5px] font-bold uppercase tracking-wide">Recomendado</span>
                              )}
                            </div>
                            <p className="text-[11px] text-zinc-500 dark:text-zinc-400 mt-0.5">{m.desc}</p>
                            <div className="flex items-center gap-1 mt-1.5 flex-wrap">
                              <span className={cn('inline-flex items-center gap-0.5 px-1.5 h-[17px] rounded-md text-[9px] font-medium', SPEED_META[m.speed].color)}>
                                <Speed className="w-2.5 h-2.5" /> {SPEED_META[m.speed].label}
                              </span>
                              {m.tags.map((t) => (
                                <span key={t} className="px-1.5 h-[17px] inline-flex items-center rounded-md bg-zinc-100 dark:bg-white/[0.06] text-[9px] font-medium text-zinc-500 dark:text-zinc-400">{t}</span>
                              ))}
                            </div>
                          </div>
                          <div className="flex flex-col items-end gap-0.5 flex-shrink-0">
                            <div className="flex items-center gap-0.5">
                              <span className="text-[11px] font-semibold tabular-nums text-zinc-700 dark:text-zinc-200">{m.cost}</span>
                              <span className="text-[8px] text-zinc-400">FNC</span>
                            </div>
                            {active && <Check className="w-3.5 h-3.5 text-zinc-900 dark:text-zinc-100" />}
                          </div>
                        </button>
                      );
                    })}
                  </div>
                ))}
              </div>
            </motion.div>
          </>
        )}
      </AnimatePresence>
    </div>
  );
}

/* ───────────────────────────────────────────────────────
   Prompt composer
   ─────────────────────────────────────────────────────── */
interface ComposerProps {
  kind: AssetKind;
  model: ModelOption;
  setModel: (m: ModelOption) => void;
  ratio: string;
  setRatio: (r: string) => void;
  onGenerate: () => void;
  prompt: string;
  setPrompt: (s: string) => void;
  refImages: RefImage[];
  onAddRefs: (files: FileList | null) => void;
  onRemoveRef: (id: string) => void;
  mode: ComposerMode;
  setMode: (m: ComposerMode) => void;
  refining: boolean;
  refinedPrompt: string | null;
  onClearRefined: () => void;
  history: string[];
  onClearHistory: () => void;
}

function Composer({
  kind, model, setModel, ratio, setRatio, onGenerate, prompt, setPrompt,
  refImages, onAddRefs, onRemoveRef,
  mode, setMode, refining, refinedPrompt, onClearRefined, history, onClearHistory,
}: ComposerProps) {
  const ref = useRef<HTMLTextAreaElement>(null);
  const fileRef = useRef<HTMLInputElement>(null);
  const [improving, setImproving] = useState(false);
  const [dragging, setDragging] = useState(false);
  const [histOpen, setHistOpen] = useState(false);
  const can = prompt.trim().length > 0 && !refining;
  const finn = mode === 'finn';
  const hasRef = refImages.length > 0;
  const finnWillGenerate = finn && isStudioGenerationIntent(prompt, kind);

  const handleImprove = useCallback(async () => {
    if (!prompt.trim() || improving) return;
    setImproving(true);
    try {
      const response = await aiStudioAPI.improvePrompt(prompt.trim());
      if (response.success && response.improvedPrompt?.trim()) {
        setPrompt(response.improvedPrompt.trim());
        toast.success('Prompt melhorado pela IA');
      } else {
        toast.error(response.error || 'Nao consegui melhorar o prompt agora.');
      }
    } catch {
      toast.error('Falha ao melhorar o prompt. Tente novamente.');
    } finally {
      setImproving(false);
      ref.current?.focus();
    }
  }, [prompt, improving, setPrompt]);

  return (
    <div
      onDragOver={(e) => { e.preventDefault(); if (!dragging) setDragging(true); }}
      onDragLeave={(e) => { e.preventDefault(); if (e.currentTarget === e.target) setDragging(false); }}
      onDrop={(e) => { e.preventDefault(); setDragging(false); onAddRefs(e.dataTransfer.files); }}
      className={cn(
        'relative rounded-[22px] border bg-white shadow-[0_2px_8px_-2px_rgba(24,24,27,0.06),0_12px_32px_-12px_rgba(24,24,27,0.12)] transition-all dark:bg-gradient-to-b dark:from-[#151518] dark:to-[#0e0e11] dark:shadow-[0_8px_40px_-12px_rgba(0,0,0,0.6)]',
        dragging
          ? 'border-emerald-400/60 ring-2 ring-emerald-500/15 dark:border-emerald-400/40 dark:ring-emerald-500/[0.12]'
          : finn
            ? 'border-zinc-300 ring-1 ring-emerald-500/[0.06] focus-within:border-emerald-400/40 focus-within:ring-emerald-500/10 dark:border-white/[0.10] dark:ring-emerald-500/[0.04] dark:focus-within:border-emerald-400/25 dark:focus-within:ring-emerald-500/10'
            : 'border-zinc-200 focus-within:border-zinc-300 dark:border-white/[0.08] dark:focus-within:border-white/[0.16]',
      )}
    >
      {/* hidden file input */}
      <input
        ref={fileRef}
        type="file"
        accept="image/*"
        multiple
        className="hidden"
        onChange={(e) => { onAddRefs(e.target.files); if (fileRef.current) fileRef.current.value = ''; }}
      />

      {/* drag overlay */}
      <AnimatePresence>
        {dragging && (
          <motion.div
            initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }}
            className="absolute inset-0 z-20 rounded-[20px] bg-white/85 dark:bg-[#101013]/90 backdrop-blur-sm flex flex-col items-center justify-center gap-2 pointer-events-none"
          >
            <Upload className="w-6 h-6 text-zinc-500 dark:text-zinc-300" />
            <p className="text-[13px] font-semibold text-zinc-700 dark:text-zinc-200" style={DISPLAY}>Solte as imagens de referência</p>
          </motion.div>
        )}
      </AnimatePresence>
      {/* mode switch row */}
      <div className="flex items-center justify-between px-3.5 pt-3 gap-3">
        <div className="inline-flex items-center gap-0.5 p-1 rounded-xl border border-zinc-200 dark:border-white/[0.08] bg-zinc-50 dark:bg-white/[0.02]">
          {([
            ['direct', 'Direto'],
            ['finn', 'Com Finn'],
          ] as const).map(([m, label]) => {
            const active = mode === m;
            return (
              <button
                key={m}
                onClick={() => setMode(m)}
                title={m === 'direct' ? 'Prompt exato para a IA' : 'IA interpreta e otimiza'}
                className={cn(
                  'h-8 px-3 inline-flex items-center gap-1.5 rounded-lg text-[12px] font-semibold transition-all',
                  active
                    ? m === 'finn'
                      ? 'bg-gradient-to-br from-emerald-500 to-emerald-600 text-white shadow-sm shadow-emerald-500/20'
                      : 'bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 shadow-sm'
                    : 'text-zinc-500 hover:text-zinc-700 dark:hover:text-zinc-200',
                )}
              >
                {m === 'finn' && <Sparkles className="w-3 h-3" />}
                {label}
              </button>
            );
          })}
        </div>
        {finn && (
          <span className="hidden sm:inline-flex items-center gap-1.5 text-[10.5px] font-medium text-zinc-400">
            <span className="w-1.5 h-1.5 rounded-full bg-emerald-500 animate-pulse flex-shrink-0" />
            Finn reescreve o prompt por você
          </span>
        )}
      </div>

      {/* refined-prompt banner: shows what Finn sent to the API */}
      <AnimatePresence>
        {finn && refinedPrompt && (
          <motion.div
            initial={{ opacity: 0, height: 0 }}
            animate={{ opacity: 1, height: 'auto' }}
            exit={{ opacity: 0, height: 0 }}
            transition={{ duration: 0.2 }}
            className="px-3.5 overflow-hidden"
          >
            <div className="mt-2.5 p-2.5 rounded-xl border border-zinc-200 dark:border-white/[0.08] bg-zinc-50 dark:bg-white/[0.03]">
              <div className="flex items-center justify-between mb-1">
                <span className="inline-flex items-center gap-1 text-[10px] font-semibold uppercase tracking-wider text-zinc-500 dark:text-zinc-400">
                  <Sparkles className="w-3 h-3" /> Prompt otimizado pelo Finn
                </span>
                <button
                  onClick={onClearRefined}
                  className="w-5 h-5 rounded-md flex items-center justify-center text-zinc-400 hover:text-zinc-600 dark:hover:text-zinc-200 hover:bg-zinc-100 dark:hover:bg-white/[0.06] transition-colors"
                >
                  <X className="w-3 h-3" />
                </button>
              </div>
              <p className="text-[11.5px] leading-relaxed text-zinc-600 dark:text-zinc-300">{refinedPrompt}</p>
            </div>
          </motion.div>
        )}
      </AnimatePresence>

      {/* reference thumbnails */}
      {hasRef && (
        <div className="flex items-center gap-1.5 px-3.5 pt-3 flex-wrap">
          {refImages.map((r) => (
            <div key={r.id} className="relative w-11 h-11 rounded-lg overflow-hidden border border-zinc-200 dark:border-white/[0.08] group/thumb">
              {/* eslint-disable-next-line @next/next/no-img-element */}
              <img src={r.url} alt={r.name} className="w-full h-full object-cover" />
              <button
                onClick={() => onRemoveRef(r.id)}
                className="absolute top-0.5 right-0.5 w-4 h-4 rounded-full bg-black/60 backdrop-blur-sm flex items-center justify-center opacity-0 group-hover/thumb:opacity-100 transition-opacity"
              >
                <X className="w-2.5 h-2.5 text-white" />
              </button>
            </div>
          ))}
          <button
            onClick={() => fileRef.current?.click()}
            title="Adicionar mais"
            className="w-11 h-11 rounded-lg border border-dashed border-zinc-300 dark:border-white/[0.12] flex items-center justify-center text-zinc-400 hover:text-zinc-600 hover:border-zinc-400 transition-colors"
          >
            <Plus className="w-4 h-4" />
          </button>
        </div>
      )}

      {/* attachment strip */}
      <div className="flex items-center gap-2 px-3.5 pt-3">
        <button
          onClick={() => fileRef.current?.click()}
          className={cn(
            'h-7 pl-1.5 pr-2.5 inline-flex items-center gap-1.5 rounded-lg border text-[11.5px] font-medium transition-colors',
            hasRef
              ? 'border-zinc-300 dark:border-white/[0.16] bg-zinc-100 dark:bg-white/[0.08] text-zinc-800 dark:text-zinc-100'
              : 'border-dashed border-zinc-300 dark:border-white/[0.12] text-zinc-500 hover:text-zinc-700 dark:hover:text-zinc-300 hover:border-zinc-400',
          )}
        >
          {hasRef ? <ImageIcon className="w-3.5 h-3.5" /> : <Upload className="w-3.5 h-3.5" />}
          {hasRef ? `${refImages.length} ${refImages.length === 1 ? 'referência' : 'referências'}` : 'Anexar referência'}
        </button>

        {/* prompt history */}
        {history.length > 0 && (
          <div className="relative">
            <button
              onClick={() => setHistOpen((o) => !o)}
              title="Prompts recentes"
              className="h-7 px-2.5 inline-flex items-center gap-1.5 rounded-lg text-[11.5px] font-medium text-zinc-500 hover:text-zinc-700 dark:hover:text-zinc-300 hover:bg-zinc-50 dark:hover:bg-white/[0.04] transition-colors"
            >
              <Clock className="w-3.5 h-3.5" /> Recentes
            </button>
            <AnimatePresence>
              {histOpen && (
                <>
                  <div className="fixed inset-0 z-30" onClick={() => setHistOpen(false)} />
                  <motion.div
                    initial={{ opacity: 0, y: 6, scale: 0.98 }}
                    animate={{ opacity: 1, y: 0, scale: 1 }}
                    exit={{ opacity: 0, y: 6, scale: 0.98 }}
                    transition={{ duration: 0.14 }}
                    className="absolute z-40 bottom-full mb-2 left-0 w-[320px] rounded-2xl border border-zinc-200 dark:border-white/[0.08] bg-white dark:bg-[#141417] shadow-xl overflow-hidden"
                  >
                    <div className="flex items-center justify-between px-3 py-2 border-b border-zinc-100 dark:border-white/[0.06]">
                      <span className="text-[10px] font-semibold uppercase tracking-wider text-zinc-400">Prompts recentes</span>
                      <button onClick={onClearHistory} className="text-[10.5px] font-medium text-zinc-400 hover:text-zinc-600 dark:hover:text-zinc-200 transition-colors">Limpar</button>
                    </div>
                    <div className="max-h-[260px] overflow-y-auto p-1.5">
                      {history.map((h, i) => (
                        <button
                          key={i}
                          onClick={() => { setPrompt(h); setHistOpen(false); ref.current?.focus(); }}
                          className="w-full flex items-start gap-2 px-2.5 py-2 rounded-xl text-left hover:bg-zinc-50 dark:hover:bg-white/[0.04] transition-colors"
                        >
                          <Clock className="w-3 h-3 text-zinc-400 mt-0.5 flex-shrink-0" />
                          <span className="text-[11.5px] text-zinc-600 dark:text-zinc-300 line-clamp-2">{h}</span>
                        </button>
                      ))}
                    </div>
                  </motion.div>
                </>
              )}
            </AnimatePresence>
          </div>
        )}

        {!finn && (
          <>
            <span className="text-[11px] text-zinc-200 dark:text-zinc-700 select-none">·</span>
            <button
              onClick={handleImprove}
              disabled={!can || improving}
              className="h-7 px-2.5 inline-flex items-center gap-1.5 rounded-lg text-[11.5px] font-medium text-zinc-500 hover:text-zinc-700 dark:hover:text-zinc-300 hover:bg-zinc-50 dark:hover:bg-white/[0.04] disabled:opacity-50 disabled:cursor-not-allowed transition-colors"
            >
              <Wand2 className={cn('w-3.5 h-3.5', improving && 'animate-spin')} />
              {improving ? 'Melhorando…' : 'Melhorar prompt'}
            </button>
          </>
        )}
      </div>

      {/* textarea */}
      <textarea
        ref={ref}
        value={prompt}
        onChange={(e) => setPrompt(e.target.value)}
        onKeyDown={(e) => { if (e.key === 'Enter' && (e.metaKey || e.ctrlKey) && can) onGenerate(); }}
        placeholder={
          finn
            ? `Conte ao Finn o que você quer${kind === 'video' ? ' no vídeo' : ''} — pode escrever do seu jeito…`
            : kind === 'video' ? 'Descreva o vídeo que você quer criar…' : 'Descreva a imagem que você quer criar…'
        }
        rows={2}
        className="studio-finn-input w-full resize-none bg-transparent px-4 pt-2.5 pb-2 text-[14px] leading-relaxed text-zinc-900 dark:text-zinc-100 placeholder-zinc-400 dark:placeholder-zinc-600"
      />

      {/* controls */}
      <div className="flex items-center gap-2 px-3.5 pb-3 pt-1 flex-wrap">
        <ModelPicker value={model} onChange={setModel} kind={kind} />

        <div className="inline-flex items-center gap-0.5 p-0.5 rounded-lg border border-zinc-200 dark:border-white/[0.08] bg-zinc-50 dark:bg-white/[0.02]">
          {RATIOS.map((r) => {
            const active = ratio === r.id;
            return (
              <button
                key={r.id}
                onClick={() => setRatio(r.id)}
                title={r.label}
                className={cn(
                  'h-7 px-2 inline-flex items-center gap-1.5 rounded-md text-[11px] font-semibold tabular-nums transition-colors',
                  active ? 'bg-white dark:bg-white/[0.10] text-zinc-900 dark:text-zinc-100 shadow-sm' : 'text-zinc-400 hover:text-zinc-600 dark:hover:text-zinc-300',
                )}
              >
                <span className="inline-block border border-current rounded-[2px] opacity-70" style={{ width: r.w / 2.4, height: r.h / 2.4 }} />
                {r.id}
              </button>
            );
          })}
        </div>

        <div className="flex-1" />

        <div className="hidden sm:flex items-center gap-1 px-2 h-7 rounded-lg bg-zinc-50 dark:bg-white/[0.03] border border-zinc-200/70 dark:border-white/[0.06]">
          <CircleDollarSign className="w-3.5 h-3.5 text-zinc-400" />
          <span className="text-[11.5px] font-semibold tabular-nums text-zinc-700 dark:text-zinc-200">{model.cost}</span>
          <span className="text-[9px] text-zinc-400">FNC</span>
        </div>

        <button
          onClick={onGenerate}
          disabled={!can}
          className={cn(
            'h-9 pl-3.5 pr-2.5 inline-flex items-center gap-2 rounded-xl text-[13px] font-semibold transition-all',
            can
              ? 'bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 hover:bg-zinc-800 dark:hover:bg-white shadow-sm active:scale-[0.98]'
              : 'bg-zinc-100 dark:bg-white/[0.05] text-zinc-400 cursor-not-allowed',
          )}
        >
          {refining ? (
            <>
              <Sparkles className="w-3.5 h-3.5 animate-pulse" />
              Finn escrevendo…
            </>
          ) : (
            <>
              {finn ? (
                <>
                  <Sparkles className="w-3.5 h-3.5" />
                  {finnWillGenerate ? 'Finn + Gerar' : 'Perguntar ao Finn'}
                </>
              ) : 'Gerar'}
              <kbd className={cn(
                'inline-flex items-center gap-0.5 px-1.5 h-5 rounded-md text-[10px] font-medium',
                can ? 'bg-white/15 dark:bg-zinc-900/10 text-white/80 dark:text-zinc-900/70' : 'bg-zinc-200 dark:bg-white/[0.06] text-zinc-400',
              )}>
                <Command className="w-2.5 h-2.5" />↵
              </kbd>
            </>
          )}
        </button>
      </div>
    </div>
  );
}

/* ───────────────────────────────────────────────────────
   Generation card
   ─────────────────────────────────────────────────────── */
function GenerationCard({ asset, onOpen, onDelete, onRetry, onToggleFav }: {
  asset: Asset;
  onOpen: () => void;
  onDelete: () => void;
  onRetry: () => void;
  onToggleFav?: () => void;
}) {
  return (
    <motion.div
      layout="position"
      initial={{ opacity: 0, scale: 0.96 }}
      animate={{ opacity: 1, scale: 1 }}
      exit={{ opacity: 0, scale: 0.96 }}
      transition={{ duration: 0.22, ease: [0.16, 1, 0.3, 1] }}
      className="group relative self-start rounded-2xl overflow-hidden border border-zinc-200 dark:border-white/[0.07] bg-white dark:bg-[#101013]"
    >
      <AssetMedia asset={asset} />

      {/* generating overlay */}
      {asset.state === 'generating' && (
        <div className="absolute inset-0 bg-white/75 dark:bg-black/55 backdrop-blur-[2px] flex flex-col items-center justify-center gap-3">
          <div className="relative w-9 h-9">
            <span className="absolute inset-0 rounded-full border-2 border-zinc-200 dark:border-white/10" />
            <motion.span
              className="absolute inset-0 rounded-full border-2 border-transparent border-t-zinc-900 dark:border-t-zinc-100"
              animate={{ rotate: 360 }}
              transition={{ repeat: Infinity, duration: 0.9, ease: 'linear' }}
            />
          </div>
          <div className="w-28 h-1 rounded-full bg-zinc-200 dark:bg-white/10 overflow-hidden">
            <motion.div
              className="h-full rounded-full bg-zinc-900 dark:bg-zinc-100"
              initial={{ width: '8%' }}
              animate={{ width: `${asset.progress ?? 60}%` }}
              transition={{ ease: 'easeOut', duration: 0.6 }}
            />
          </div>
          <span className="text-[10.5px] font-medium text-zinc-500 dark:text-zinc-400">{asset.model}</span>
        </div>
      )}

      {/* failed overlay */}
      {asset.state === 'failed' && (
        <div className="absolute inset-0 bg-white/85 dark:bg-black/65 flex flex-col items-center justify-center gap-2 px-4 text-center">
          <div className="w-9 h-9 rounded-full bg-red-50 dark:bg-red-500/10 flex items-center justify-center">
            <X className="w-4 h-4 text-red-500" />
          </div>
          <span className="text-[11px] font-medium text-zinc-600 dark:text-zinc-300">Falha na geração</span>
          {asset.error && (
            <span className="max-w-[180px] text-[10px] leading-snug text-zinc-500 dark:text-zinc-400">
              {asset.error}
            </span>
          )}
          <button onClick={onRetry} className="text-[11px] font-semibold text-zinc-900 dark:text-zinc-100 inline-flex items-center gap-1 hover:opacity-70 transition-opacity">
            <RefreshCw className="w-3 h-3" /> Tentar novamente
          </button>
        </div>
      )}

      {/* done: top badges + hover toolbar */}
      {asset.state === 'done' && (
        <>
          <div className="absolute top-2 left-2 z-20 flex items-center gap-1 pointer-events-none">
            <span className="px-1.5 h-5 inline-flex items-center rounded-md bg-black/55 backdrop-blur-sm text-white text-[9.5px] font-semibold tabular-nums">{asset.ratio}</span>
            {asset.kind === 'video' && (
              <span className="px-1.5 h-5 inline-flex items-center gap-0.5 rounded-md bg-black/55 backdrop-blur-sm text-white text-[9.5px] font-semibold">
                <Play className="w-2.5 h-2.5 fill-current" /> Vídeo
              </span>
            )}
          </div>

          {/* favorite star (top-right) */}
          {onToggleFav && (
            <button
              onClick={(e) => { e.stopPropagation(); onToggleFav(); }}
              title={asset.fav ? 'Remover dos favoritos' : 'Favoritar'}
              className={cn(
                'absolute top-2 right-2 z-20 w-7 h-7 rounded-lg backdrop-blur-sm flex items-center justify-center transition-all',
                asset.fav
                  ? 'bg-black/55 opacity-100'
                  : 'bg-white/15 hover:bg-white/25 opacity-0 group-hover:opacity-100',
              )}
            >
              <Star className={cn('w-3.5 h-3.5', asset.fav ? 'text-amber-400 fill-amber-400' : 'text-white')} />
            </button>
          )}

          <div className="absolute inset-x-0 bottom-0 z-20 p-2 bg-gradient-to-t from-black/65 via-black/15 to-transparent opacity-0 group-hover:opacity-100 transition-opacity">
            <div className="flex items-center justify-between gap-2">
              <p className="text-[10.5px] text-white/90 line-clamp-1 flex-1 min-w-0">{asset.prompt}</p>
              <div className="flex items-center gap-0.5 flex-shrink-0">
                {[
                  { icon: Maximize2, fn: onOpen, label: 'Expandir' },
                  { icon: Download, fn: () => downloadAsset(asset), label: 'Baixar' },
                  { icon: Trash2, fn: onDelete, label: 'Excluir' },
                ].map((b, i) => (
                  <button
                    type="button"
                    key={i}
                    onClick={(e) => { e.preventDefault(); e.stopPropagation(); b.fn(); }}
                    title={b.label}
                    className="w-7 h-7 rounded-lg bg-white/15 hover:bg-white/25 backdrop-blur-sm flex items-center justify-center transition-colors"
                  >
                    <b.icon className="w-3.5 h-3.5 text-white" />
                  </button>
                ))}
              </div>
            </div>
          </div>

          <button type="button" onClick={onOpen} className="absolute inset-0 z-10" aria-label="Abrir" />
        </>
      )}
    </motion.div>
  );
}

/* ───────────────────────────────────────────────────────
   Inspector panel (right)
   ─────────────────────────────────────────────────────── */
function InspectorSection({ icon: Icon, label, children }: { icon: LucideIcon; label: string; children: React.ReactNode }) {
  return (
    <div className="py-4 border-b border-zinc-100 dark:border-white/[0.05] last:border-0">
      <div className="flex items-center gap-2 mb-2.5">
        <span className="flex h-5 w-5 items-center justify-center rounded-md bg-emerald-50 text-emerald-600 dark:bg-emerald-500/10 dark:text-emerald-400">
          <Icon className="h-3 w-3" />
        </span>
        <span className="text-[10.5px] font-semibold uppercase tracking-wider text-zinc-500 dark:text-zinc-400">{label}</span>
      </div>
      {children}
    </div>
  );
}

interface InspectorProps {
  style: string; setStyle: (s: string) => void;
  brand: boolean; setBrand: (b: boolean) => void;
  count: number; setCount: (n: number) => void;
  refImages: RefImage[];
  onAddRefs: (files: FileList | null) => void;
  onRemoveRef: (id: string) => void;
}

function InspectorBody({ style, setStyle, brand, setBrand, count, setCount, refImages, onAddRefs, onRemoveRef }: InspectorProps) {
  const fileRef = useRef<HTMLInputElement>(null);
  return (
    <>
      <div className="px-4">
        {/* style */}
        <InspectorSection icon={Palette} label="Estilo Visual">
          <div className="flex flex-wrap gap-1.5">
            {STYLES.map((s) => {
              const active = s === style;
              return (
                <button
                  key={s}
                  onClick={() => setStyle(s)}
                  className={cn(
                    'h-7 px-2.5 rounded-lg text-[11.5px] font-medium transition-colors border',
                    active
                      ? 'bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 border-zinc-900 dark:border-zinc-100'
                      : 'bg-white dark:bg-white/[0.03] text-zinc-600 dark:text-zinc-300 border-zinc-200 dark:border-white/[0.08] hover:border-zinc-300 dark:hover:border-white/[0.16]',
                  )}
                >
                  {s}
                </button>
              );
            })}
          </div>
        </InspectorSection>

        {/* count */}
        <InspectorSection icon={LayoutGrid} label="Variações por geração">
          <div className="inline-flex items-center gap-0.5 p-0.5 rounded-lg border border-zinc-200 dark:border-white/[0.08] bg-zinc-50 dark:bg-white/[0.02] w-full">
            {[1, 2, 4].map((n) => {
              const active = count === n;
              return (
                <button
                  key={n}
                  onClick={() => setCount(n)}
                  className={cn(
                    'flex-1 h-8 rounded-md text-[12px] font-semibold tabular-nums transition-colors',
                    active ? 'bg-white dark:bg-white/[0.10] text-zinc-900 dark:text-zinc-100 shadow-sm' : 'text-zinc-400 hover:text-zinc-600 dark:hover:text-zinc-300',
                  )}
                >
                  {n}×
                </button>
              );
            })}
          </div>
          <p className="mt-1.5 text-[10.5px] text-zinc-400">
            {count === 1 ? 'Gera 1 variação por prompt' : `Gera ${count} variações em paralelo`}
          </p>
        </InspectorSection>

        {/* brand kit */}
        <InspectorSection icon={Building2} label="Brand Kit">
          <button
            onClick={() => setBrand(!brand)}
            className="w-full flex items-center justify-between p-2.5 rounded-xl border border-zinc-200 dark:border-white/[0.08] hover:border-zinc-300 dark:hover:border-white/[0.14] transition-colors"
          >
            <div className="flex items-center gap-2.5">
              <div className="w-8 h-8 rounded-lg bg-zinc-100 dark:bg-white/[0.06] flex items-center justify-center">
                <Building2 className="w-4 h-4 text-zinc-500 dark:text-zinc-400" />
              </div>
              <div className="text-left">
                <p className="text-[12px] font-semibold text-zinc-900 dark:text-zinc-100">Aplicar logo</p>
                <p className="text-[10.5px] text-zinc-500 dark:text-zinc-400">Marca d&apos;água no canto</p>
              </div>
            </div>
            <span className={cn('w-9 h-5 rounded-full relative transition-colors flex-shrink-0', brand ? 'bg-zinc-900 dark:bg-zinc-100' : 'bg-zinc-200 dark:bg-white/[0.12]')}>
              <motion.span
                layout
                className={cn('absolute top-0.5 w-4 h-4 rounded-full shadow-sm', brand ? 'bg-white dark:bg-zinc-900' : 'bg-white')}
                animate={{ left: brand ? 18 : 2 }}
                transition={{ type: 'spring', stiffness: 500, damping: 35 }}
              />
            </span>
          </button>
        </InspectorSection>

        {/* references — synced with the composer's reference images */}
        <InspectorSection icon={Layers} label="Referências de Estilo">
          <input
            ref={fileRef}
            type="file"
            accept="image/*"
            multiple
            className="hidden"
            onChange={(e) => { onAddRefs(e.target.files); if (fileRef.current) fileRef.current.value = ''; }}
          />
          <div className="grid grid-cols-3 gap-1.5">
            {refImages.map((r) => (
              <div key={r.id} className="relative rounded-lg overflow-hidden border border-zinc-200 dark:border-white/[0.08] group/ref" style={{ aspectRatio: '1' }}>
                {/* eslint-disable-next-line @next/next/no-img-element */}
                <img src={r.url} alt={r.name} className="w-full h-full object-cover" />
                <button
                  onClick={() => onRemoveRef(r.id)}
                  title="Remover"
                  className="absolute top-1 right-1 w-4 h-4 rounded-full bg-black/55 backdrop-blur-sm flex items-center justify-center opacity-0 group-hover/ref:opacity-100 transition-opacity"
                >
                  <X className="w-2.5 h-2.5 text-white" />
                </button>
              </div>
            ))}
            {refImages.length < 6 && (
              <button
                onClick={() => fileRef.current?.click()}
                title="Adicionar referência"
                className="rounded-lg border border-dashed border-zinc-300 dark:border-white/[0.12] flex items-center justify-center text-zinc-400 hover:text-zinc-600 hover:border-zinc-400 transition-colors"
                style={{ aspectRatio: '1' }}
              >
                <Plus className="w-4 h-4" />
              </button>
            )}
          </div>
          <p className="mt-2 text-[10.5px] text-zinc-400">
            {refImages.length > 0
              ? `${refImages.length}/6 ${refImages.length === 1 ? 'referência' : 'referências'} · guiam o estilo gerado`
              : 'Adicione imagens para guiar o estilo gerado'}
          </p>
        </InspectorSection>
      </div>
    </>
  );
}

// Docked inspector (lg+).
function Inspector(props: InspectorProps) {
  return (
    <aside className="hidden lg:flex flex-col w-[280px] flex-shrink-0 border-l border-zinc-200 dark:border-white/[0.06] bg-white dark:bg-[#0b0b0d] overflow-y-auto">
      <div className="px-4 py-3.5 border-b border-zinc-100 dark:border-white/[0.05] flex items-center gap-2 flex-shrink-0">
        <SlidersHorizontal className="w-4 h-4 text-zinc-400" />
        <span className="text-[13px] font-semibold text-zinc-900 dark:text-zinc-100" style={DISPLAY}>Ajustes</span>
      </div>
      <div className="flex-1 overflow-y-auto">
        <InspectorBody {...props} />
      </div>
    </aside>
  );
}

// Mobile inspector bottom-sheet.
function InspectorSheet({ open, onClose, ...props }: InspectorProps & { open: boolean; onClose: () => void }) {
  return (
    <AnimatePresence>
      {open && (
        <>
          <motion.div
            initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }}
            className="fixed inset-0 z-[55] bg-black/40 backdrop-blur-sm lg:hidden" onClick={onClose}
          />
          <motion.div
            initial={{ y: '100%' }} animate={{ y: 0 }} exit={{ y: '100%' }}
            transition={{ type: 'spring', stiffness: 380, damping: 38 }}
            className="fixed z-[55] inset-x-0 bottom-0 lg:hidden max-h-[82vh] rounded-t-3xl border-t border-zinc-200 dark:border-white/[0.08] bg-white dark:bg-[#0b0b0d] flex flex-col overflow-hidden"
          >
            <div className="px-4 py-3.5 border-b border-zinc-100 dark:border-white/[0.05] flex items-center justify-between flex-shrink-0">
              <div className="flex items-center gap-2">
                <SlidersHorizontal className="w-4 h-4 text-zinc-400" />
                <span className="text-[14px] font-semibold text-zinc-900 dark:text-zinc-100" style={DISPLAY}>Ajustes</span>
              </div>
              <button onClick={onClose} className="w-8 h-8 rounded-lg hover:bg-zinc-100 dark:hover:bg-white/[0.06] flex items-center justify-center transition-colors">
                <X className="w-4 h-4 text-zinc-500" />
              </button>
            </div>
            <div className="flex-1 overflow-y-auto pb-[env(safe-area-inset-bottom)]">
              <InspectorBody {...props} />
            </div>
          </motion.div>
        </>
      )}
    </AnimatePresence>
  );
}

/* ───────────────────────────────────────────────────────
   Detail drawer (modal)
   ─────────────────────────────────────────────────────── */
function DetailDrawer({ asset, onClose, onRemix, onToggleFav }: { asset: Asset | null; onClose: () => void; onRemix: (prompt: string) => void; onToggleFav?: (id: string) => void }) {
  const [copied, setCopied] = useState(false);
  const [zoomed, setZoomed] = useState(false);

  useEffect(() => { setZoomed(false); }, [asset]);

  const handleCopy = useCallback(() => {
    if (!asset) return;
    navigator.clipboard.writeText(asset.prompt).then(() => {
      setCopied(true);
      setTimeout(() => setCopied(false), 1800);
    });
  }, [asset]);

  return (
    <AnimatePresence>
      {asset && (
        <>
          <motion.div
            initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }}
            className="fixed inset-0 z-50 bg-black/40 backdrop-blur-sm"
            onClick={onClose}
          />
          <motion.div
            initial={{ opacity: 0, scale: 0.97, y: 12 }}
            animate={{ opacity: 1, scale: 1, y: 0 }}
            exit={{ opacity: 0, scale: 0.97, y: 12 }}
            transition={{ duration: 0.2, ease: [0.16, 1, 0.3, 1] }}
            className="fixed z-50 inset-0 m-auto h-fit max-h-[88vh] w-[min(900px,92vw)] rounded-3xl overflow-hidden border border-zinc-200 dark:border-white/[0.08] bg-white dark:bg-[#0e0e11] shadow-2xl flex flex-col md:flex-row"
          >
            {/* preview */}
            <div className="relative md:w-[58%] bg-zinc-50 dark:bg-black/30 flex items-center justify-center p-6 min-h-[200px] overflow-hidden">
              <motion.div
                animate={{ scale: zoomed ? 1.6 : 1 }}
                transition={{ type: 'spring', stiffness: 260, damping: 28 }}
                onClick={() => asset.kind === 'image' && asset.url && setZoomed((z) => !z)}
                className={cn('w-full max-w-md rounded-2xl overflow-hidden shadow-lg ring-1 ring-black/5', asset.kind === 'image' && asset.url ? (zoomed ? 'cursor-zoom-out' : 'cursor-zoom-in') : '')}
              >
                <AssetMedia asset={asset} />
              </motion.div>
              {asset.kind === 'image' && asset.url && (
                <button
                  onClick={() => setZoomed((z) => !z)}
                  title={zoomed ? 'Reduzir' : 'Ampliar'}
                  className="absolute bottom-3 right-3 w-8 h-8 rounded-lg bg-black/55 backdrop-blur-sm flex items-center justify-center hover:bg-black/70 transition-colors"
                >
                  <ZoomIn className="w-4 h-4 text-white" />
                </button>
              )}
            </div>

            {/* meta panel */}
            <div className="md:w-[42%] flex flex-col">
              <div className="px-5 py-4 border-b border-zinc-100 dark:border-white/[0.06] flex items-center justify-between">
                <div className="flex items-center gap-2">
                  <span className="w-8 h-8 rounded-lg bg-zinc-100 dark:bg-white/[0.06] flex items-center justify-center">
                    {asset.kind === 'video' ? <Video className="w-4 h-4 text-zinc-500" /> : <ImageIcon className="w-4 h-4 text-zinc-500" />}
                  </span>
                  <div>
                    <p className="text-[13px] font-semibold text-zinc-900 dark:text-zinc-100" style={DISPLAY}>{asset.model}</p>
                    <p className="text-[10.5px] text-zinc-500">{asset.ratio} · {asset.cost} FNC</p>
                  </div>
                </div>
                <div className="flex items-center gap-1">
                  {onToggleFav && (
                    <button
                      onClick={() => onToggleFav(asset.id)}
                      title={asset.fav ? 'Remover dos favoritos' : 'Favoritar'}
                      className="w-8 h-8 rounded-lg hover:bg-zinc-100 dark:hover:bg-white/[0.06] flex items-center justify-center transition-colors"
                    >
                      <Star className={cn('w-4 h-4', asset.fav ? 'text-amber-400 fill-amber-400' : 'text-zinc-500')} />
                    </button>
                  )}
                  <button onClick={onClose} className="w-8 h-8 rounded-lg hover:bg-zinc-100 dark:hover:bg-white/[0.06] flex items-center justify-center transition-colors">
                    <X className="w-4 h-4 text-zinc-500" />
                  </button>
                </div>
              </div>

              <div className="flex-1 overflow-y-auto px-5 py-4 space-y-4">
                <div>
                  <p className="text-[11px] font-semibold uppercase tracking-wider text-zinc-400 mb-1.5">Prompt usado</p>
                  <p className="text-[13px] leading-relaxed text-zinc-700 dark:text-zinc-200">{asset.prompt}</p>
                </div>
                <button
                  onClick={handleCopy}
                  className="inline-flex items-center gap-1.5 text-[12px] font-medium text-zinc-600 dark:text-zinc-300 hover:text-zinc-900 dark:hover:text-zinc-100 transition-colors"
                >
                  {copied ? <Check className="w-3.5 h-3.5 text-emerald-600" /> : <Copy className="w-3.5 h-3.5" />}
                  {copied ? 'Copiado!' : 'Copiar prompt'}
                </button>

                <div className="pt-2 border-t border-zinc-100 dark:border-white/[0.06]">
                  <p className="text-[11px] font-semibold uppercase tracking-wider text-zinc-400 mb-2">Detalhes</p>
                  <div className="space-y-1.5">
                    {[
                      ['Modelo', asset.model],
                      ['Proporção', asset.ratio],
                      ['Tipo', asset.kind === 'video' ? 'Vídeo' : 'Imagem'],
                      ['Custo', `${asset.cost} FNC`],
                    ].map(([k, v]) => (
                      <div key={k} className="flex items-center justify-between">
                        <span className="text-[11.5px] text-zinc-500">{k}</span>
                        <span className="text-[11.5px] font-medium text-zinc-800 dark:text-zinc-200">{v}</span>
                      </div>
                    ))}
                  </div>
                </div>
              </div>

              <div className="px-5 py-3.5 border-t border-zinc-100 dark:border-white/[0.06] grid grid-cols-2 gap-2">
                <button
                  onClick={() => { onRemix(asset.prompt); onClose(); }}
                  className="h-10 rounded-xl border border-zinc-200 dark:border-white/[0.08] text-[13px] font-semibold text-zinc-700 dark:text-zinc-200 hover:bg-zinc-50 dark:hover:bg-white/[0.04] inline-flex items-center justify-center gap-1.5 transition-colors"
                >
                  <Wand2 className="w-4 h-4" /> Remixar
                </button>
                <button
                  onClick={() => downloadAsset(asset)}
                  className="h-10 rounded-xl bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-[13px] font-semibold hover:bg-zinc-800 dark:hover:bg-white inline-flex items-center justify-center gap-1.5 transition-colors"
                >
                  <Download className="w-4 h-4" /> Baixar
                </button>
              </div>
            </div>
          </motion.div>
        </>
      )}
    </AnimatePresence>
  );
}

/* ───────────────────────────────────────────────────────
   Empty canvas (presets)
   ─────────────────────────────────────────────────────── */
function EmptyCanvas({ onPreset }: { onPreset: (hint: string) => void }) {
  return (
    <div className="max-w-3xl mx-auto py-10">
      <div className="text-center mb-8">
        <motion.h2
          initial={{ opacity: 0, y: 8 }} animate={{ opacity: 1, y: 0 }}
          className="text-[28px] font-bold tracking-tight text-zinc-900 dark:text-zinc-50"
          style={DISPLAY}
        >
          Crie como um profissional.
        </motion.h2>
        <motion.p
          initial={{ opacity: 0, y: 8 }} animate={{ opacity: 1, y: 0 }}
          transition={{ delay: 0.05 }}
          className="text-[14px] text-zinc-500 dark:text-zinc-400 mt-1.5"
        >
          Descreva sua ideia ou comece com um preset abaixo.
        </motion.p>
      </div>

      <div className="grid grid-cols-1 sm:grid-cols-2 gap-3">
        {PRESETS.map((p, i) => {
          const Icon = p.icon;
          return (
            <motion.button
              key={p.id}
              initial={{ opacity: 0, y: 12 }} animate={{ opacity: 1, y: 0 }}
              transition={{ delay: 0.08 + i * 0.05 }}
              onClick={() => onPreset(p.hint)}
              className="group text-left p-4 rounded-2xl border border-zinc-200 dark:border-white/[0.07] bg-white dark:bg-[#101013] hover:border-zinc-300 dark:hover:border-white/[0.14] hover:shadow-md hover:shadow-zinc-900/5 transition-all"
            >
              <div className="w-9 h-9 rounded-xl bg-zinc-100 dark:bg-white/[0.06] flex items-center justify-center mb-3 group-hover:scale-105 transition-transform">
                <Icon className="w-[18px] h-[18px] text-zinc-600 dark:text-zinc-300" />
              </div>
              <p className="text-[13.5px] font-semibold text-zinc-900 dark:text-zinc-100">{p.title}</p>
              <p className="text-[11.5px] text-zinc-500 dark:text-zinc-400 mt-0.5 leading-relaxed">{p.desc}</p>
              <div className="mt-3 flex items-center gap-1 text-[11px] font-medium text-zinc-400 group-hover:text-zinc-600 dark:group-hover:text-zinc-300 transition-colors">
                Usar este preset <ArrowRight className="w-3 h-3" />
              </div>
            </motion.button>
          );
        })}
      </div>
    </div>
  );
}

/* ───────────────────────────────────────────────────────
   Library section
   ─────────────────────────────────────────────────────── */
function LibraryView({
  assets,
  onOpen,
  onDelete,
  onToggleFav,
  onRetry,
}: {
  assets: Asset[];
  onOpen: (a: Asset) => void;
  onDelete: (id: string) => void;
  onToggleFav: (id: string) => void;
  onRetry: (asset: Asset) => void;
}) {
  const [q, setQ] = useState('');
  const [filter, setFilter] = useState<'all' | 'image' | 'video' | 'fav'>('all');

  const filtered = useMemo(() => {
    let list = assets.filter((a) => a.state === 'done');
    if (filter === 'fav') list = list.filter((a) => a.fav);
    else if (filter !== 'all') list = list.filter((a) => a.kind === filter);
    if (q.trim()) list = list.filter((a) => a.prompt.toLowerCase().includes(q.trim().toLowerCase()) || a.model.toLowerCase().includes(q.trim().toLowerCase()));
    return list;
  }, [assets, filter, q]);

  const favCount = useMemo(() => assets.filter((a) => a.state === 'done' && a.fav).length, [assets]);

  return (
    <div className="max-w-5xl mx-auto">
      {/* toolbar */}
      <div className="flex flex-col sm:flex-row items-start sm:items-center gap-3 mb-5">
        <div className="relative flex-1 max-w-xs">
          <Search className="absolute left-2.5 top-1/2 -translate-y-1/2 w-3.5 h-3.5 text-zinc-400 pointer-events-none" />
          <input
            value={q}
            onChange={(e) => setQ(e.target.value)}
            placeholder="Buscar por prompt ou modelo…"
            className="w-full h-8 pl-8 pr-3 rounded-lg border border-zinc-200 dark:border-white/[0.08] bg-white dark:bg-white/[0.03] text-[12.5px] text-zinc-700 dark:text-zinc-200 placeholder-zinc-400 focus:outline-none focus:border-zinc-300 dark:focus:border-white/[0.16] transition-colors"
          />
        </div>

        <div className="inline-flex items-center gap-0.5 p-0.5 rounded-lg border border-zinc-200 dark:border-white/[0.08] bg-zinc-50 dark:bg-white/[0.02]">
          {([['all', 'Todos'], ['image', 'Imagens'], ['video', 'Vídeos'], ['fav', 'Favoritos']] as const).map(([v, l]) => (
            <button
              key={v}
              onClick={() => setFilter(v)}
              className={cn(
                'h-7 px-3 inline-flex items-center gap-1 rounded-md text-[11.5px] font-medium transition-colors',
                filter === v ? 'bg-white dark:bg-white/[0.10] text-zinc-900 dark:text-zinc-100 shadow-sm' : 'text-zinc-400 hover:text-zinc-600 dark:hover:text-zinc-300',
              )}
            >
              {v === 'fav' && <Star className={cn('w-3 h-3', filter === 'fav' && 'text-amber-400 fill-amber-400')} />}
              {l}
              {v === 'fav' && favCount > 0 && <span className="text-[9px] tabular-nums opacity-70">{favCount}</span>}
            </button>
          ))}
        </div>

        <div className="flex items-center gap-1.5 text-[12px] text-zinc-500">
          <Filter className="w-3.5 h-3.5" />
          <span>{filtered.length} {filtered.length === 1 ? 'asset' : 'assets'}</span>
        </div>
      </div>

      {filtered.length === 0 ? (
        <div className="py-20 text-center">
          <div className="w-12 h-12 rounded-2xl bg-zinc-100 dark:bg-white/[0.06] flex items-center justify-center mx-auto mb-3">
            <FolderOpen className="w-5 h-5 text-zinc-400" />
          </div>
          <p className="text-[14px] font-semibold text-zinc-600 dark:text-zinc-300">Nenhum asset encontrado</p>
          <p className="text-[12px] text-zinc-400 mt-1">Tente ajustar o filtro ou crie novos assets no Studio.</p>
        </div>
      ) : (
        <div className="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3">
          <AnimatePresence mode="popLayout">
            {filtered.map((a) => (
              <GenerationCard key={a.id} asset={a} onOpen={() => onOpen(a)} onDelete={() => onDelete(a.id)} onRetry={() => onRetry(a)} onToggleFav={() => onToggleFav(a.id)} />
            ))}
          </AnimatePresence>
        </div>
      )}
    </div>
  );
}

/* ───────────────────────────────────────────────────────
   Ad Factory view
   ─────────────────────────────────────────────────────── */
const FACTORY_STEPS = [
  { n: 1, title: 'Briefing', desc: 'Produto, público-alvo e objetivo da campanha', done: false },
  { n: 2, title: 'Copy', desc: 'Headlines, textos e CTAs gerados pela IA', done: false },
  { n: 3, title: 'Visuais', desc: 'Imagens e vídeos alinhados à mensagem', done: false },
  { n: 4, title: 'Pacote', desc: 'Rascunho salvo para ativacao em campanhas', done: false },
];

type FactoryPackDraft = {
  headline: string;
  primaryText: string;
  cta: string;
  hashtags: string[];
  imagePrompt: string;
  videoScript: string[];
  assetUrls: string[];
  warnings: string[];
};

function normalizeFactoryStringArray(value: unknown): string[] {
  if (Array.isArray(value)) {
    return value.map((item) => String(item || '').trim()).filter(Boolean);
  }
  if (typeof value === 'string') {
    return value
      .split(/[\n,;]/)
      .map((item) => item.trim())
      .filter(Boolean);
  }
  return [];
}

function goalToCreativeGoal(goal: string): 'awareness' | 'conversion' | 'retargeting' {
  const normalized = goal.toLowerCase();
  if (normalized.includes('aware') || normalized.includes('engaj')) return 'awareness';
  if (normalized.includes('lead')) return 'retargeting';
  return 'conversion';
}

function placementForPlatform(platform: string) {
  const normalized = platform.toLowerCase();
  if (normalized.includes('google')) return 'google_display_landscape' as const;
  if (normalized.includes('tiktok')) return 'meta_story' as const;
  if (normalized.includes('linkedin')) return 'google_display_landscape' as const;
  return 'instagram_feed' as const;
}

function buildFactoryDraft(response: Awaited<ReturnType<typeof aiStudioAPI.adPack>>, product: string): FactoryPackDraft {
  const firstVariation = response.pack?.variations?.[0];
  const assetUrls = Array.isArray(response.assets)
    ? response.assets.map((asset: AiCreativeAsset) => asset.previewUrl).filter(Boolean)
    : [];

  return {
    headline: firstVariation?.post?.headline || firstVariation?.message || `Campanha para ${product}`,
    primaryText: firstVariation?.post?.primaryText || firstVariation?.briefing || response.pack?.briefing || '',
    cta: firstVariation?.post?.cta || 'Saiba mais',
    hashtags: normalizeFactoryStringArray(firstVariation?.hashtags || response.pack?.hashtags),
    imagePrompt: firstVariation?.imagePrompt || response.pack?.imagePrompt || '',
    videoScript: normalizeFactoryStringArray(firstVariation?.videoScript || response.pack?.videoScript),
    assetUrls,
    warnings: response.warnings || [],
  };
}

function clipFactoryField(value: string | undefined, max: number): string {
  const normalized = String(value || '').trim();
  return normalized.length > max ? normalized.slice(0, max) : normalized;
}

function FactoryView() {
  const [step, setStep] = useState(1);
  const [done, setDone] = useState<number[]>([]);
  const [briefing, setBriefing] = useState({ product: '', audience: '', goal: 'Vendas', platform: 'Meta' });
  const [loading, setLoading] = useState(false);
  const [packDraft, setPackDraft] = useState<FactoryPackDraft | null>(null);
  const [packPersistedId, setPackPersistedId] = useState<string | null>(null);
  const [factoryError, setFactoryError] = useState<string | null>(null);

  const handleAdvance = useCallback(async () => {
    if (step === 1 && !briefing.product.trim()) { toast.error('Informe o produto/serviço'); return; }
    if (!hasActiveCompany()) {
      toast.error('Selecione uma empresa ativa para criar rascunhos de campanha.');
      return;
    }
    setLoading(true);
    setFactoryError(null);
    try {
      if (step === 1) {
        const response = await aiStudioAPI.adPack({
          productName: briefing.product.trim(),
          prompt: [
            `Produto/servico: ${briefing.product.trim()}`,
            briefing.audience.trim() ? `Publico-alvo: ${briefing.audience.trim()}` : '',
            `Objetivo: ${briefing.goal}`,
            `Plataforma: ${briefing.platform}`,
          ].filter(Boolean).join('\n'),
          goal: goalToCreativeGoal(briefing.goal),
          format: briefing.platform === 'Google' || briefing.platform === 'LinkedIn' ? 'landscape' : 'story',
          output: 'image',
          studioVersion: 'v2',
          placementId: placementForPlatform(briefing.platform),
          ctaId: 'learn_more',
          ctaTarget: { destinationUrl: 'https://finnextho.com' },
        });

        if (!response.success) {
          throw new Error(response.error || 'Falha ao gerar pacote de campanha.');
        }

        setPackDraft(buildFactoryDraft(response, briefing.product.trim()));
        setDone((current) => Array.from(new Set([...current, 1])));
        setStep(2);
        return;
      }

      if (step === 2) {
        if (!packDraft) throw new Error('Gere a copy antes de avancar.');
        setDone((current) => Array.from(new Set([...current, 2])));
        setStep(3);
        return;
      }

      if (step === 3) {
        if (!packDraft) throw new Error('Gere o pacote antes de salvar.');
        const saved = await aiStudioAPI.createCampaignDraft({
          format: briefing.platform === 'Google' || briefing.platform === 'LinkedIn' ? 'landscape' : 'story',
          goal: goalToCreativeGoal(briefing.goal),
          title: clipFactoryField(`Rascunho ${briefing.platform} - ${briefing.product.trim()}`, 180),
          description: clipFactoryField(`Produto: ${briefing.product}; Publico: ${briefing.audience || 'nao informado'}; Objetivo: ${briefing.goal}; Plataforma: ${briefing.platform}`, 1000),
          productName: clipFactoryField(briefing.product.trim(), 180),
          platform: briefing.platform,
          copy: {
            headline: clipFactoryField(packDraft.headline, 90),
            primaryText: clipFactoryField(packDraft.primaryText, 600),
            cta: clipFactoryField(packDraft.cta, 80),
          },
          hashtags: normalizeFactoryStringArray(packDraft.hashtags).map((tag) => clipFactoryField(tag, 80)).filter(Boolean).slice(0, 40),
          videoScript: normalizeFactoryStringArray(packDraft.videoScript).map((line) => clipFactoryField(line, 240)).filter(Boolean).slice(0, 20),
          imagePrompt: clipFactoryField(packDraft.imagePrompt, 4000),
          assetUrls: packDraft.assetUrls.map((url) => clipFactoryField(url, 12000)).filter(Boolean).slice(0, 20),
          tags: ['ai-studio', 'ad-factory', `platform:${briefing.platform}`, `goal:${briefing.goal}`],
          notes: clipFactoryField(`Rascunho interno salvo pelo AI Studio. Publicacao real exige ativacao manual/governada no modulo Campanhas. Assets: ${packDraft.assetUrls.length}.`, 4000),
        });
        setPackPersistedId(saved?.draft?._id || saved?.data?._id || saved?.draft?.id || saved?.data?.id || null);
        setDone((current) => Array.from(new Set([...current, 3])));
        setStep(4);
      }
    } catch (error) {
      const message = error instanceof Error ? error.message : 'Falha ao processar o Ad Factory.';
      setFactoryError(message);
      toast.error(message);
    } finally {
      setLoading(false);
    }
  }, [step, briefing, packDraft]);

  const steps = FACTORY_STEPS.map((s) => ({ ...s, done: done.includes(s.n) }));

  return (
    <div className="max-w-3xl mx-auto py-6">
      <div className="mb-6">
        <h2 className="text-[22px] font-bold tracking-tight text-zinc-900 dark:text-zinc-50" style={DISPLAY}>
          Campanha completa em 4 passos
        </h2>
        <p className="text-[13.5px] text-zinc-500 dark:text-zinc-400 mt-1">
          Copy + visual + estrategia, gerados juntos e salvos como rascunho governado.
        </p>
      </div>

      {factoryError && (
        <div className="mb-4 rounded-2xl border border-red-200 bg-red-50 px-4 py-3 text-[12.5px] text-red-700 dark:border-red-500/20 dark:bg-red-500/10 dark:text-red-300">
          {factoryError}
        </div>
      )}

      {/* step list */}
      <div className="space-y-2 mb-6">
        {steps.map((s, i) => {
          const isActive = s.n === step;
          return (
            <motion.div
              key={s.n}
              initial={{ opacity: 0, x: -8 }} animate={{ opacity: 1, x: 0 }}
              transition={{ delay: i * 0.06 }}
              className={cn(
                'flex items-center gap-4 p-4 rounded-2xl border transition-colors',
                s.done
                  ? 'border-zinc-200 dark:border-white/[0.08] bg-white dark:bg-[#101013]'
                  : isActive
                    ? 'border-zinc-300 dark:border-white/[0.14] bg-white dark:bg-[#101013] ring-1 ring-zinc-200 dark:ring-white/[0.06]'
                    : 'border-dashed border-zinc-200 dark:border-white/[0.07] bg-zinc-50/50 dark:bg-white/[0.01] opacity-60',
              )}
            >
              <div className={cn(
                'w-9 h-9 rounded-full flex items-center justify-center flex-shrink-0 text-[13px] font-bold transition-colors',
                s.done ? 'bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900' : isActive ? 'bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900' : 'bg-zinc-100 dark:bg-white/[0.06] text-zinc-400',
              )}>
                {s.done ? <Check className="w-4 h-4" /> : s.n}
              </div>
              <div className="flex-1 min-w-0">
                <p className="text-[14px] font-semibold text-zinc-900 dark:text-zinc-100">{s.title}</p>
                <p className="text-[12px] text-zinc-500 dark:text-zinc-400">{s.desc}</p>
              </div>
              {s.done && <span className="text-[11px] font-medium text-zinc-400 flex-shrink-0">Concluído</span>}
              {isActive && !s.done && (
                <span className="text-[11px] font-semibold text-zinc-600 dark:text-zinc-300 flex-shrink-0">Em andamento</span>
              )}
            </motion.div>
          );
        })}
      </div>

      {/* active form */}
      {step === 1 && (
        <motion.div
          key="briefing-form"
          initial={{ opacity: 0, y: 8 }} animate={{ opacity: 1, y: 0 }}
          className="p-5 rounded-2xl border border-zinc-200 dark:border-white/[0.08] bg-white dark:bg-[#101013] space-y-4"
        >
          <p className="text-[13px] font-semibold text-zinc-900 dark:text-zinc-100" style={DISPLAY}>Briefing da Campanha</p>

          <div className="space-y-1">
            <label className="text-[11px] font-semibold uppercase tracking-wider text-zinc-500">Produto ou serviço *</label>
            <input
              value={briefing.product}
              onChange={(e) => setBriefing((b) => ({ ...b, product: e.target.value }))}
              placeholder="Ex: Tênis esportivo X1 Pro"
              className="w-full h-9 px-3 rounded-xl border border-zinc-200 dark:border-white/[0.08] bg-zinc-50 dark:bg-white/[0.03] text-[13px] text-zinc-900 dark:text-zinc-100 placeholder-zinc-400 focus:outline-none focus:border-zinc-300 dark:focus:border-white/[0.16] transition-colors"
            />
          </div>

          <div className="space-y-1">
            <label className="text-[11px] font-semibold uppercase tracking-wider text-zinc-500">Público-alvo</label>
            <input
              value={briefing.audience}
              onChange={(e) => setBriefing((b) => ({ ...b, audience: e.target.value }))}
              placeholder="Ex: Homens 25-40 anos, praticantes de corrida"
              className="w-full h-9 px-3 rounded-xl border border-zinc-200 dark:border-white/[0.08] bg-zinc-50 dark:bg-white/[0.03] text-[13px] text-zinc-900 dark:text-zinc-100 placeholder-zinc-400 focus:outline-none focus:border-zinc-300 dark:focus:border-white/[0.16] transition-colors"
            />
          </div>

          <div className="grid grid-cols-2 gap-3">
            <div className="space-y-1">
              <label className="text-[11px] font-semibold uppercase tracking-wider text-zinc-500">Objetivo</label>
              <select
                value={briefing.goal}
                onChange={(e) => setBriefing((b) => ({ ...b, goal: e.target.value }))}
                className="w-full h-9 px-3 rounded-xl border border-zinc-200 dark:border-white/[0.08] bg-zinc-50 dark:bg-white/[0.03] text-[13px] text-zinc-900 dark:text-zinc-100 focus:outline-none transition-colors appearance-none"
              >
                {['Vendas', 'Leads', 'Awareness', 'Engajamento'].map((g) => <option key={g}>{g}</option>)}
              </select>
            </div>
            <div className="space-y-1">
              <label className="text-[11px] font-semibold uppercase tracking-wider text-zinc-500">Plataforma</label>
              <select
                value={briefing.platform}
                onChange={(e) => setBriefing((b) => ({ ...b, platform: e.target.value }))}
                className="w-full h-9 px-3 rounded-xl border border-zinc-200 dark:border-white/[0.08] bg-zinc-50 dark:bg-white/[0.03] text-[13px] text-zinc-900 dark:text-zinc-100 focus:outline-none transition-colors appearance-none"
              >
                {['Meta', 'Google', 'TikTok', 'LinkedIn'].map((p) => <option key={p}>{p}</option>)}
              </select>
            </div>
          </div>
        </motion.div>
      )}

      {step === 2 && done.includes(1) && (
        <motion.div
          key="copy-form"
          initial={{ opacity: 0, y: 8 }} animate={{ opacity: 1, y: 0 }}
          className="p-5 rounded-2xl border border-zinc-200 dark:border-white/[0.08] bg-white dark:bg-[#101013] space-y-3"
        >
          <p className="text-[13px] font-semibold text-zinc-900 dark:text-zinc-100" style={DISPLAY}>Copy gerada pela IA</p>
          {[
            { label: 'Headline principal', value: packDraft?.headline || `Campanha para ${briefing.product || 'seu produto'}` },
            { label: 'Texto principal', value: packDraft?.primaryText || 'Copy aguardando retorno da IA.' },
            { label: 'CTA', value: packDraft?.cta || 'Saiba mais' },
          ].map((item) => (
            <div key={item.label} className="p-3 rounded-xl bg-zinc-50 dark:bg-white/[0.03] border border-zinc-200 dark:border-white/[0.07]">
              <p className="text-[10px] font-semibold uppercase tracking-wider text-zinc-400 mb-1">{item.label}</p>
              <p className="text-[13px] text-zinc-800 dark:text-zinc-100">{item.value}</p>
            </div>
          ))}
        </motion.div>
      )}

      {step >= 3 && done.includes(2) && (
        <motion.div
          key="visual-step"
          initial={{ opacity: 0, y: 8 }} animate={{ opacity: 1, y: 0 }}
          className="p-5 rounded-2xl border border-zinc-200 dark:border-white/[0.08] bg-white dark:bg-[#101013]"
        >
          <p className="text-[13px] font-semibold text-zinc-900 dark:text-zinc-100 mb-3" style={DISPLAY}>Visuais recomendados</p>
          <div className="grid grid-cols-3 gap-2">
            {packDraft?.assetUrls.length ? packDraft.assetUrls.slice(0, 3).map((url) => (
              <div key={url} className="rounded-xl overflow-hidden border border-zinc-200 dark:border-white/[0.07] bg-zinc-100 dark:bg-white/[0.03]">
                {/* eslint-disable-next-line @next/next/no-img-element */}
                <img src={url} alt="Visual gerado pelo Ad Factory" className="aspect-[4/5] w-full object-cover" />
              </div>
            )) : [0.15, 0.5, 0.8].map((tone) => (
              <div key={tone} className="rounded-xl overflow-hidden border border-zinc-200 dark:border-white/[0.07]">
                <AssetSurface tone={tone} ratio="4:5" />
              </div>
            ))}
          </div>
          <p className="mt-2 text-[11px] text-zinc-500">{packDraft?.assetUrls.length ? `${packDraft.assetUrls.length} visual(is) retornado(s) pela IA` : 'Previa conceitual: a API nao retornou preview de midia neste pacote'} para {briefing.platform || 'Meta'}.</p>
          {packDraft?.warnings.length ? <p className="mt-2 text-[11px] text-amber-600 dark:text-amber-400">{packDraft.warnings.join(' ? ')}</p> : null}
        </motion.div>
      )}

      {step === 4 && done.includes(3) ? (
        <motion.div
          key="done"
          initial={{ opacity: 0, scale: 0.97 }} animate={{ opacity: 1, scale: 1 }}
          className="p-6 rounded-2xl border border-zinc-200 dark:border-white/[0.08] bg-white dark:bg-[#101013] text-center"
        >
          <div className="w-12 h-12 rounded-full bg-zinc-900 dark:bg-zinc-100 flex items-center justify-center mx-auto mb-3">
            <Check className="w-6 h-6 text-white dark:text-zinc-900" />
          </div>
          <p className="text-[16px] font-bold text-zinc-900 dark:text-zinc-100" style={DISPLAY}>Rascunho salvo</p>
          <p className="text-[12.5px] text-zinc-500 mt-1">Pacote salvo como ad_pack na galeria. Publicacao real exige revisao e ativacao no modulo Campanhas.</p>
          {packPersistedId && <p className="mt-2 text-[10.5px] text-zinc-400">ID do rascunho: {packPersistedId}</p>}
          <Link
            href="/business/ads/campaigns"
            className="mt-4 h-10 px-6 rounded-xl bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-[13px] font-semibold hover:bg-zinc-800 dark:hover:bg-white transition-colors inline-flex items-center gap-2"
          >
            <ArrowRight className="w-4 h-4" /> Abrir campanhas
          </Link>
        </motion.div>
      ) : (
        <button
          onClick={handleAdvance}
          disabled={loading}
          className="mt-2 w-full h-11 rounded-2xl bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-[14px] font-semibold hover:bg-zinc-800 dark:hover:bg-white disabled:opacity-60 inline-flex items-center justify-center gap-2 transition-colors"
          style={DISPLAY}
        >
          {loading ? (
            <>
              <RefreshCw className="w-4 h-4 animate-spin" />
              {step === 1 ? 'Gerando copy…' : step === 2 ? 'Gerando visuais…' : 'Montando pacote…'}
            </>
          ) : (
            <>
              <Zap className="w-4 h-4" />
              {step === 1 ? 'Gerar pacote com IA' : step === 2 ? 'Revisar visuais' : step === 3 ? 'Salvar rascunho' : 'Abrir campanhas'}
            </>
          )}
        </button>
      )}
    </div>
  );
}

/* ───────────────────────────────────────────────────────
   Section empty state (for Image Lab / Video Lab)
   ─────────────────────────────────────────────────────── */
function SectionEmpty({ kind, onCreate, onFinn }: { kind: AssetKind; onCreate?: () => void; onFinn?: () => void }) {
  return (
    <div className="max-w-sm mx-auto py-20 text-center">
      <div className="w-14 h-14 rounded-2xl bg-zinc-100 dark:bg-white/[0.06] flex items-center justify-center mx-auto mb-4">
        {kind === 'video' ? <Video className="w-6 h-6 text-zinc-400" /> : <ImageIcon className="w-6 h-6 text-zinc-400" />}
      </div>
      <p className="text-[15px] font-semibold text-zinc-700 dark:text-zinc-200" style={DISPLAY}>
        {kind === 'video' ? 'Nenhum vídeo ainda' : 'Nenhuma imagem ainda'}
      </p>
      <p className="text-[12.5px] text-zinc-400 mt-1.5 leading-relaxed">
        {kind === 'video'
          ? 'Descreva uma cena e a IA gera o vídeo. Os resultados aparecerão aqui.'
          : 'Descreva uma imagem e a IA gera para você. Os resultados aparecerão aqui.'}
      </p>
      {(onCreate || onFinn) && (
        <div className="mt-5 flex items-center justify-center gap-2">
          {onFinn && (
            <button
              onClick={onFinn}
              className="h-9 pl-3 pr-3.5 inline-flex items-center gap-1.5 rounded-xl bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-[12.5px] font-semibold hover:bg-zinc-800 dark:hover:bg-white transition-colors"
            >
              <span className="w-1.5 h-1.5 rounded-full bg-emerald-400" />
              <Sparkles className="w-3.5 h-3.5" /> Criar com Finn
            </button>
          )}
          {onCreate && (
            <button
              onClick={onCreate}
              className="h-9 px-3.5 inline-flex items-center gap-1.5 rounded-xl border border-zinc-200 dark:border-white/[0.08] text-[12.5px] font-semibold text-zinc-700 dark:text-zinc-200 hover:bg-zinc-50 dark:hover:bg-white/[0.04] transition-colors"
            >
              Ir para Criar <ArrowRight className="w-3.5 h-3.5" />
            </button>
          )}
        </div>
      )}
    </div>
  );
}

/* ───────────────────────────────────────────────────────
   Templates gallery
   ─────────────────────────────────────────────────────── */
const TEMPLATE_CATEGORIES = ['Todos', 'E-commerce', 'Promoção', 'Lançamento', 'Social', 'Branding'];
const TEMPLATES = [
  { id: 't1', title: 'Produto em fundo limpo', cat: 'E-commerce', kind: 'image' as AssetKind, ratio: '1:1', tone: 0.12, prompt: 'produto em fundo branco minimalista, sombra suave, luz de estúdio, catálogo premium' },
  { id: 't2', title: 'Oferta com selo de desconto', cat: 'Promoção', kind: 'image' as AssetKind, ratio: '4:5', tone: 0.4, prompt: 'banner de oferta com selo "50% OFF", cores vibrantes, tipografia bold, CTA destacado' },
  { id: 't3', title: 'Teaser de lançamento', cat: 'Lançamento', kind: 'video' as AssetKind, ratio: '9:16', tone: 0.7, prompt: 'produto surgindo da escuridão com luz dramática, suspense, revelação cinematográfica' },
  { id: 't4', title: 'Carrossel lifestyle', cat: 'Social', kind: 'image' as AssetKind, ratio: '1:1', tone: 0.55, prompt: 'pessoa usando o produto em ambiente real, luz natural, estilo lifestyle autêntico' },
  { id: 't5', title: 'Story interativo', cat: 'Social', kind: 'image' as AssetKind, ratio: '9:16', tone: 0.3, prompt: 'story vertical com espaço para enquete, fundo gradiente da marca, produto em destaque' },
  { id: 't6', title: 'Hero de marca', cat: 'Branding', kind: 'image' as AssetKind, ratio: '16:9', tone: 0.85, prompt: 'imagem hero institucional, identidade visual forte, composição editorial premium' },
  { id: 't7', title: 'Combo promocional', cat: 'Promoção', kind: 'image' as AssetKind, ratio: '4:5', tone: 0.65, prompt: 'kit de produtos agrupados, etiqueta de preço promocional, fundo colorido chamativo' },
  { id: 't8', title: 'Unboxing em vídeo', cat: 'E-commerce', kind: 'video' as AssetKind, ratio: '9:16', tone: 0.2, prompt: 'mãos abrindo a embalagem do produto, close-up, luz suave, satisfação do unboxing' },
];

function TemplatesView({ onUse }: { onUse: (t: typeof TEMPLATES[number]) => void }) {
  const [cat, setCat] = useState('Todos');
  const list = cat === 'Todos' ? TEMPLATES : TEMPLATES.filter((t) => t.cat === cat);

  return (
    <div className="max-w-5xl mx-auto">
      <div className="mb-5">
        <h2 className="text-[20px] font-bold tracking-tight text-zinc-900 dark:text-zinc-50" style={DISPLAY}>Templates prontos</h2>
        <p className="text-[13px] text-zinc-500 dark:text-zinc-400 mt-1">Comece de um modelo profissional e personalize com seu produto.</p>
      </div>

      <div className="flex items-center gap-1.5 mb-5 flex-wrap">
        {TEMPLATE_CATEGORIES.map((c) => (
          <button
            key={c}
            onClick={() => setCat(c)}
            className={cn(
              'h-7 px-3 rounded-lg text-[11.5px] font-medium transition-colors border',
              cat === c
                ? 'bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 border-zinc-900 dark:border-zinc-100'
                : 'bg-white dark:bg-white/[0.03] text-zinc-600 dark:text-zinc-300 border-zinc-200 dark:border-white/[0.08] hover:border-zinc-300 dark:hover:border-white/[0.16]',
            )}
          >
            {c}
          </button>
        ))}
      </div>

      <div className="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3">
        {list.map((t, i) => (
          <motion.button
            key={t.id}
            initial={{ opacity: 0, y: 10 }} animate={{ opacity: 1, y: 0 }} transition={{ delay: i * 0.03 }}
            onClick={() => onUse(t)}
            className="group text-left rounded-2xl overflow-hidden border border-zinc-200 dark:border-white/[0.07] bg-white dark:bg-[#101013] hover:border-zinc-300 dark:hover:border-white/[0.14] hover:shadow-md transition-all"
          >
            <div className="relative">
              <AssetSurface tone={t.tone} ratio={t.ratio} />
              <div className="absolute top-2 left-2 flex items-center gap-1">
                <span className="px-1.5 h-5 inline-flex items-center rounded-md bg-black/55 backdrop-blur-sm text-white text-[9px] font-semibold">{t.cat}</span>
                {t.kind === 'video' && (
                  <span className="px-1.5 h-5 inline-flex items-center gap-0.5 rounded-md bg-black/55 backdrop-blur-sm text-white text-[9px] font-semibold">
                    <Play className="w-2.5 h-2.5 fill-current" /> Vídeo
                  </span>
                )}
              </div>
              <div className="absolute inset-0 bg-black/40 opacity-0 group-hover:opacity-100 flex items-center justify-center transition-opacity">
                <span className="px-3 h-8 inline-flex items-center gap-1.5 rounded-lg bg-white text-zinc-900 text-[12px] font-semibold">
                  <Wand2 className="w-3.5 h-3.5" /> Usar template
                </span>
              </div>
            </div>
            <div className="p-3">
              <p className="text-[12.5px] font-semibold text-zinc-900 dark:text-zinc-100 truncate">{t.title}</p>
              <p className="text-[10.5px] text-zinc-500 dark:text-zinc-400 line-clamp-1 mt-0.5">{t.prompt}</p>
            </div>
          </motion.button>
        ))}
      </div>
    </div>
  );
}

/* ───────────────────────────────────────────────────────
   Brand Kit
   ─────────────────────────────────────────────────────── */
function BrandKitView({ brand, setBrand, demoMode }: { brand: boolean; setBrand: (b: boolean) => void; demoMode: boolean }) {
  const [colors, setColors] = useState(['#18181b', '#71717a', '#e4e4e7']);
  const [tone, setTone] = useState('Profissional');
  const [saving, setSaving] = useState(false);
  const TONES = ['Profissional', 'Casual', 'Premium', 'Divertido', 'Inspirador', 'Direto'];

  // Load brand kit from API on mount
  useEffect(() => {
    if (!hasActiveCompany()) return;
    aiStudioAPI.getBrandKit().then((res) => {
      const kit = res?.brandKit;
      if (!kit) return;
      const loaded: string[] = [];
      if (kit.primaryColor) loaded.push(kit.primaryColor);
      if (kit.secondaryColor) loaded.push(kit.secondaryColor);
      if (kit.accentColor) loaded.push(kit.accentColor);
      if (loaded.length) setColors(loaded);
      if (kit.toneOfVoice) setTone(kit.toneOfVoice);
      if (kit.logoUrl) setBrand(true);
    }).catch(() => {});
  }, [setBrand]);

  return (
    <div className="max-w-3xl mx-auto">
      <div className="mb-5">
        <h2 className="text-[20px] font-bold tracking-tight text-zinc-900 dark:text-zinc-50" style={DISPLAY}>Brand Kit</h2>
        <p className="text-[13px] text-zinc-500 dark:text-zinc-400 mt-1">A IA usa estes elementos para manter a consistência da sua marca em toda geração.</p>
      </div>

      <div className="space-y-4">
        {/* logo */}
        <div className="p-4 rounded-2xl border border-zinc-200 dark:border-white/[0.08] bg-white dark:bg-[#101013]">
          <div className="flex items-center justify-between mb-3">
            <div className="flex items-center gap-2">
              <Building2 className="w-4 h-4 text-zinc-400" />
              <span className="text-[13px] font-semibold text-zinc-900 dark:text-zinc-100" style={DISPLAY}>Logotipo</span>
            </div>
            <button
              onClick={() => setBrand(!brand)}
              className={cn('w-9 h-5 rounded-full relative transition-colors', brand ? 'bg-zinc-900 dark:bg-zinc-100' : 'bg-zinc-200 dark:bg-white/[0.12]')}
            >
              <motion.span layout className={cn('absolute top-0.5 w-4 h-4 rounded-full shadow-sm', brand ? 'bg-white dark:bg-zinc-900' : 'bg-white')} animate={{ left: brand ? 18 : 2 }} transition={{ type: 'spring', stiffness: 500, damping: 35 }} />
            </button>
          </div>
          <div className="flex items-center gap-3">
            <div className="w-16 h-16 rounded-xl border border-dashed border-zinc-300 dark:border-white/[0.12] flex items-center justify-center text-zinc-400 hover:border-zinc-400 cursor-pointer transition-colors">
              <Upload className="w-5 h-5" />
            </div>
            <div className="flex-1">
              <p className="text-[12px] text-zinc-600 dark:text-zinc-300">Envie seu logo (PNG transparente recomendado)</p>
              <p className="text-[10.5px] text-zinc-400 mt-0.5">{brand ? 'Aplicado como marca d’água nas gerações' : 'Desativado'}</p>
            </div>
          </div>
        </div>

        {/* colors */}
        <div className="p-4 rounded-2xl border border-zinc-200 dark:border-white/[0.08] bg-white dark:bg-[#101013]">
          <div className="flex items-center gap-2 mb-3">
            <Palette className="w-4 h-4 text-zinc-400" />
            <span className="text-[13px] font-semibold text-zinc-900 dark:text-zinc-100" style={DISPLAY}>Paleta de cores</span>
          </div>
          <div className="flex items-center gap-2">
            {colors.map((c, i) => (
              <div key={i} className="flex flex-col items-center gap-1.5">
                <input
                  type="color"
                  value={c}
                  onChange={(e) => setColors((prev) => prev.map((x, j) => j === i ? e.target.value : x))}
                  className="w-12 h-12 rounded-xl border border-zinc-200 dark:border-white/[0.08] cursor-pointer bg-transparent"
                />
                <span className="text-[9.5px] font-mono text-zinc-400 uppercase">{c}</span>
              </div>
            ))}
            <button className="w-12 h-12 rounded-xl border border-dashed border-zinc-300 dark:border-white/[0.12] flex items-center justify-center text-zinc-400 hover:border-zinc-400 transition-colors self-start">
              <Plus className="w-4 h-4" />
            </button>
          </div>
        </div>

        {/* tone of voice */}
        <div className="p-4 rounded-2xl border border-zinc-200 dark:border-white/[0.08] bg-white dark:bg-[#101013]">
          <div className="flex items-center gap-2 mb-3">
            <Type className="w-4 h-4 text-zinc-400" />
            <span className="text-[13px] font-semibold text-zinc-900 dark:text-zinc-100" style={DISPLAY}>Tom de voz</span>
          </div>
          <div className="flex flex-wrap gap-1.5">
            {TONES.map((t) => (
              <button
                key={t}
                onClick={() => setTone(t)}
                className={cn(
                  'h-8 px-3 rounded-lg text-[12px] font-medium transition-colors border',
                  tone === t
                    ? 'bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 border-zinc-900 dark:border-zinc-100'
                    : 'bg-white dark:bg-white/[0.03] text-zinc-600 dark:text-zinc-300 border-zinc-200 dark:border-white/[0.08] hover:border-zinc-300 dark:hover:border-white/[0.16]',
                )}
              >
                {t}
              </button>
            ))}
          </div>
        </div>

        <button
          onClick={async () => {
            setSaving(true);
            try {
              if (!hasActiveCompany()) {
                toast.error('Selecione uma empresa ativa para salvar o Brand Kit');
                return;
              }
              const response = await aiStudioAPI.upsertBrandKit({
                brandName: 'Minha Marca',
                primaryColor: colors[0] || '#18181b',
                secondaryColor: colors[1],
                accentColor: colors[2],
                toneOfVoice: tone,
              });
              if (!response?.success) throw new Error(response?.message || response?.error || 'brand_kit_save_failed');
              toast.success('Brand Kit salvo');
            } catch (error) {
              console.warn('[AI Studio] Brand Kit save failed', error);
              toast.error('Erro ao salvar Brand Kit');
            } finally {
              setSaving(false);
            }
          }}
          disabled={saving}
          className="w-full h-11 rounded-2xl bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-[13.5px] font-semibold hover:bg-zinc-800 dark:hover:bg-white disabled:opacity-60 transition-colors inline-flex items-center justify-center gap-2"
          style={DISPLAY}
        >
          {saving ? <RefreshCw className="w-4 h-4 animate-spin" /> : <Check className="w-4 h-4" />}
          {saving ? 'Salvando…' : 'Salvar Brand Kit'}
        </button>
      </div>
    </div>
  );
}

/* ───────────────────────────────────────────────────────
   Credits / Billing (real ledger when available)
   ─────────────────────────────────────────────────────── */
interface LedgerRow { id: string; kind: string; description: string; amountFnc: number; createdAt?: string; }
interface RechargePackage {
  id: string;
  fnc: number;
  brl?: number | null;
  label: string;
  popular?: boolean;
  priceId?: string;
  creditType?: string;
  enabled?: boolean;
  currency?: string | null;
}

const DEMO_RECHARGE_PACKAGES: RechargePackage[] = [
  { id: 'r1', fnc: 500, brl: 49, label: 'Starter' },
  { id: 'r2', fnc: 1200, brl: 99, label: 'Pro', popular: true },
  { id: 'r3', fnc: 3000, brl: 219, label: 'Business' },
];

function CreditsView({ credits, demoMode, onRecharge }: { credits: number; demoMode: boolean; onRecharge: (pack: RechargePackage) => Promise<void> | void }) {
  const [ledger, setLedger] = useState<LedgerRow[]>([]);
  const [loading, setLoading] = useState(true);
  const [packs, setPacks] = useState<RechargePackage[]>(demoMode ? DEMO_RECHARGE_PACKAGES : []);
  const [loadingPacks, setLoadingPacks] = useState(false);
  const [checkoutPackId, setCheckoutPackId] = useState<string | null>(null);

  useEffect(() => {
    let alive = true;
    (async () => {
      if (demoMode || !hasActiveCompany()) {
        // demo ledger
        setLedger([
          { id: 'd1', kind: 'debit', description: 'Geração de imagem · Nano Banana', amountFnc: -12, createdAt: new Date(Date.now() - 36e5).toISOString() },
          { id: 'd2', kind: 'debit', description: 'Geração de vídeo · Veo 3.1', amountFnc: -140, createdAt: new Date(Date.now() - 72e5).toISOString() },
          { id: 'd3', kind: 'grant', description: 'Pacote Pro recarregado', amountFnc: 1200, createdAt: new Date(Date.now() - 864e5).toISOString() },
          { id: 'd4', kind: 'debit', description: 'Geração de imagem · Imagen 4', amountFnc: -18, createdAt: new Date(Date.now() - 9e7).toISOString() },
        ]);
        setLoading(false);
        return;
      }
      try {
        const res = await aiStudioAPI.getCreditLedger(20);
        if (alive && Array.isArray(res?.entries)) {
          setLedger(res.entries.map((e) => ({
            id: e.id,
            kind: e.kind,
            description: e.description || e.feature || e.operation || e.source || 'Movimentação',
            amountFnc: e.kind === 'debit' ? -Math.abs(e.amountFnc) : Math.abs(e.amountFnc),
            createdAt: e.createdAt,
          })));
        }
      } catch {
        /* keep empty */
      } finally {
        if (alive) setLoading(false);
      }
    })();
    return () => { alive = false; };
  }, [demoMode]);

  useEffect(() => {
    let alive = true;
    (async () => {
      if (demoMode || !hasActiveCompany()) {
        setPacks(DEMO_RECHARGE_PACKAGES);
        return;
      }
      setLoadingPacks(true);
      try {
        const catalog = await businessSubscriptionAPI.listCreditPacks();
        const studioPacks = catalog
          .filter((pack: BusinessAICreditPackCatalogItem) => pack.creditType === 'studio_credits')
          .map((pack, index): RechargePackage => ({
            id: pack.packId,
            fnc: pack.credits,
            brl: pack.unitAmount,
            label: pack.name,
            popular: index === 0,
            priceId: pack.priceId,
            creditType: pack.creditType,
            enabled: pack.enabled,
            currency: pack.currency,
          }));
        if (alive) setPacks(studioPacks);
      } catch {
        if (alive) setPacks([]);
      } finally {
        if (alive) setLoadingPacks(false);
      }
    })();
    return () => { alive = false; };
  }, [demoMode]);

  const fmtDate = (iso?: string) => {
    if (!iso) return '';
    try { return new Date(iso).toLocaleDateString('pt-BR', { day: '2-digit', month: 'short', hour: '2-digit', minute: '2-digit' }); }
    catch { return ''; }
  };

  return (
    <div className="max-w-3xl mx-auto">
      <div className="mb-5">
        <h2 className="text-[20px] font-bold tracking-tight text-zinc-900 dark:text-zinc-50" style={DISPLAY}>Créditos FNC</h2>
        <p className="text-[13px] text-zinc-500 dark:text-zinc-400 mt-1">Gerencie seu saldo e acompanhe o consumo do Studio.</p>
      </div>

      {/* balance hero */}
      <div className={cn(
        'p-5 rounded-2xl border mb-5',
        credits < 50
          ? 'border-amber-200 dark:border-amber-500/20 bg-amber-50 dark:bg-amber-500/[0.06]'
          : 'border-zinc-200 dark:border-white/[0.08] bg-zinc-900 dark:bg-white/[0.04]',
      )}>
        <p className={cn('text-[11px] font-semibold uppercase tracking-wider', credits < 50 ? 'text-amber-500' : 'text-zinc-400')}>
          {credits < 50 ? '⚠ Saldo baixo' : 'Saldo disponível'}
        </p>
        <div className="flex items-baseline gap-2 mt-1">
          <span className={cn('text-[36px] font-bold tabular-nums leading-none', credits < 50 ? 'text-amber-600 dark:text-amber-400' : 'text-white dark:text-zinc-100')} style={DISPLAY}>
            {credits.toLocaleString('pt-BR')}
          </span>
          <span className={cn('text-[14px] font-semibold', credits < 50 ? 'text-amber-400' : 'text-zinc-400')}>FNC</span>
        </div>
        {credits < 50 && (
          <p className="text-[11px] text-amber-600/80 dark:text-amber-400/80 mt-1.5">Recarregue para continuar gerando criativos.</p>
        )}
      </div>

      {/* recharge packages */}
      <p className="text-[13px] font-semibold text-zinc-900 dark:text-zinc-100 mb-2.5" style={DISPLAY}>Recarregar</p>
      <div className="grid grid-cols-1 sm:grid-cols-3 gap-3 mb-6">
        {loadingPacks && (
          <div className="col-span-full p-4 rounded-2xl border border-zinc-200 dark:border-white/[0.08] bg-white dark:bg-[#101013] text-[12px] text-zinc-500">
            Carregando pacotes Stripe...
          </div>
        )}
        {!loadingPacks && packs.length === 0 && (
          <div className="col-span-full p-4 rounded-2xl border border-amber-200 dark:border-amber-500/20 bg-amber-50 dark:bg-amber-500/[0.06] text-[12px] text-amber-700 dark:text-amber-300">
            Nenhum pacote de creditos Studio esta configurado para checkout Stripe.
          </div>
        )}
        {!loadingPacks && packs.map((p) => (
          <button
            key={p.id}
            onClick={async () => {
              setCheckoutPackId(p.id);
              try { await onRecharge(p); }
              finally { setCheckoutPackId(null); }
            }}
            disabled={!demoMode && (!p.enabled || !p.priceId || checkoutPackId === p.id)}
            className={cn(
              'relative p-4 rounded-2xl border text-left transition-all hover:shadow-md',
              !demoMode && (!p.enabled || !p.priceId) && 'opacity-60 cursor-not-allowed',
              p.popular
                ? 'border-zinc-900 dark:border-zinc-100 bg-white dark:bg-[#101013] ring-1 ring-zinc-900 dark:ring-zinc-100'
                : 'border-zinc-200 dark:border-white/[0.08] bg-white dark:bg-[#101013] hover:border-zinc-300 dark:hover:border-white/[0.16]',
            )}
          >
            {p.popular && (
              <span className="absolute -top-2 left-4 px-2 h-4 inline-flex items-center rounded-full bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-[8.5px] font-bold uppercase tracking-wide">Popular</span>
            )}
            <p className="text-[11px] font-semibold uppercase tracking-wider text-zinc-400">{p.label}</p>
            <p className="text-[24px] font-bold tabular-nums text-zinc-900 dark:text-zinc-100 mt-1 leading-none" style={DISPLAY}>{p.fnc.toLocaleString('pt-BR')}</p>
            <p className="text-[11px] text-zinc-400 mt-0.5">FNC</p>
            <div className="mt-3 h-8 rounded-lg bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-[12px] font-semibold flex items-center justify-center">
              {checkoutPackId === p.id
                ? 'Abrindo...'
                : !demoMode && (!p.enabled || !p.priceId)
                  ? 'Stripe pendente'
                  : p.brl != null
                    ? `${p.currency || 'BRL'} ${p.brl}`
                    : 'Checkout'}
            </div>
          </button>
        ))}
      </div>

      {/* ledger */}
      <p className="text-[13px] font-semibold text-zinc-900 dark:text-zinc-100 mb-2.5" style={DISPLAY}>Histórico</p>
      <div className="rounded-2xl border border-zinc-200 dark:border-white/[0.08] bg-white dark:bg-[#101013] overflow-hidden">
        {loading ? (
          <div className="p-8 text-center text-[12px] text-zinc-400">Carregando histórico…</div>
        ) : ledger.length === 0 ? (
          <div className="p-8 text-center text-[12px] text-zinc-400">Nenhuma movimentação ainda</div>
        ) : (
          ledger.map((row, i) => {
            const positive = row.amountFnc > 0;
            return (
              <div key={row.id} className={cn('flex items-center gap-3 px-4 py-3', i > 0 && 'border-t border-zinc-100 dark:border-white/[0.05]')}>
                <div className={cn('w-8 h-8 rounded-lg flex items-center justify-center flex-shrink-0', positive ? 'bg-emerald-50 dark:bg-emerald-500/10' : 'bg-zinc-100 dark:bg-white/[0.06]')}>
                  {positive ? <TrendingUp className="w-4 h-4 text-emerald-600 dark:text-emerald-400" /> : <TrendingDown className="w-4 h-4 text-zinc-400" />}
                </div>
                <div className="flex-1 min-w-0">
                  <p className="text-[12.5px] font-medium text-zinc-800 dark:text-zinc-200 truncate">{row.description}</p>
                  <p className="text-[10.5px] text-zinc-400 flex items-center gap-1"><Clock className="w-2.5 h-2.5" /> {fmtDate(row.createdAt)}</p>
                </div>
                <span className={cn('text-[13px] font-semibold tabular-nums flex-shrink-0', positive ? 'text-emerald-600 dark:text-emerald-400' : 'text-zinc-700 dark:text-zinc-300')}>
                  {positive ? '+' : ''}{row.amountFnc.toLocaleString('pt-BR')}
                </span>
              </div>
            );
          })
        )}
      </div>
    </div>
  );
}

/* ───────────────────────────────────────────────────────
   Finn chat panel
   ─────────────────────────────────────────────────────── */

// Render **bold** and \n line breaks from Finn responses.
function FinnMessageContent({ text }: { text: string }) {
  const lines = text.split('\n');
  return (
    <>
      {lines.map((line, li) => {
        const parts = line.split(/\*\*(.+?)\*\*/g);
        return (
          <React.Fragment key={li}>
            {parts.map((p, pi) =>
              pi % 2 === 1
                ? <strong key={pi} className="font-semibold">{p}</strong>
                : p
            )}
            {li < lines.length - 1 && <br />}
          </React.Fragment>
        );
      })}
    </>
  );
}

const STUDIO_FINN_QUICK_ACTIONS = [
  'Sugira um prompt premium para este produto',
  'Melhore a copy para conversao',
  'Crie uma imagem 1:1 com fundo premium',
  'Transforme este briefing em video curto',
];

let studioFinnStylesInjected = false;

const injectStudioFinnStyles = () => {
  if (studioFinnStylesInjected || typeof document === 'undefined') return;
  studioFinnStylesInjected = true;
  const style = document.createElement('style');
  style.setAttribute('data-studio-finn-chat', '');
  style.textContent = `
    @keyframes studio-finn-shimmer {
      0%, 100% { background-position: 120% 50%; }
      50% { background-position: -20% 50%; }
    }
    .studio-finn-shimmer {
      display: inline-block;
      background-image: linear-gradient(90deg, #52525b 0%, #71717a 34%, #18181b 50%, #71717a 66%, #52525b 100%);
      background-size: 240% 100%;
      animation: studio-finn-shimmer 3.2s ease-in-out infinite;
      background-clip: text;
      -webkit-background-clip: text;
      color: transparent;
      -webkit-text-fill-color: transparent;
    }
    .dark .studio-finn-shimmer {
      background-image: linear-gradient(90deg, rgb(113 113 122) 0%, rgb(161 161 170) 34%, rgb(250 250 250) 50%, rgb(161 161 170) 66%, rgb(113 113 122) 100%);
    }
    @keyframes studio-finn-ripple {
      0% { transform: scale(0.85); opacity: 0.55; }
      100% { transform: scale(2.1); opacity: 0; }
    }
    .studio-finn-ripple {
      animation: studio-finn-ripple 2.6s cubic-bezier(0.16, 1, 0.3, 1) infinite;
    }
    @keyframes studio-finn-thinking-dot {
      0%, 80%, 100% { transform: translateY(0); opacity: 0.35; }
      40% { transform: translateY(-3px); opacity: 1; }
    }
    .studio-finn-thinking-dot {
      animation: studio-finn-thinking-dot 1.2s ease-in-out infinite;
    }
    @keyframes studio-finn-caret {
      0%, 45% { opacity: 1; }
      46%, 100% { opacity: 0; }
    }
    .studio-finn-caret {
      animation: studio-finn-caret 0.9s steps(1) infinite;
    }
    @keyframes studio-finn-rail-flow {
      0% { transform: translateY(-40%); opacity: 0; }
      20%, 70% { opacity: 0.8; }
      100% { transform: translateY(140%); opacity: 0; }
    }
    .studio-finn-rail-flow::after {
      content: "";
      position: absolute;
      left: 0;
      top: 0;
      width: 1px;
      height: 38px;
      background: linear-gradient(to bottom, transparent, rgb(16 185 129 / 0.9), transparent);
      animation: studio-finn-rail-flow 1.8s ease-in-out infinite;
    }
    /* Kill any native/blue focus ring on the Finn input — the emerald glow on
       the wrapper (focus-within) is the only focus affordance. Overrides the
       global .chat-input:focus blue border that bleeds in. */
    .studio-finn-input,
    .studio-finn-input:focus,
    .studio-finn-input:focus-visible {
      outline: none !important;
      box-shadow: none !important;
      border-color: transparent !important;
      -webkit-tap-highlight-color: transparent;
    }
    @media (prefers-reduced-motion: reduce) {
      .studio-finn-shimmer {
        animation: none !important;
        background: none !important;
        color: #71717a !important;
        -webkit-text-fill-color: #71717a !important;
      }
      .dark .studio-finn-shimmer {
        color: rgb(161 161 170) !important;
        -webkit-text-fill-color: rgb(161 161 170) !important;
      }
      .studio-finn-ripple { animation: none !important; opacity: 0 !important; }
      .studio-finn-thinking-dot,
      .studio-finn-caret,
      .studio-finn-rail-flow::after {
        animation: none !important;
      }
    }
  `;
  document.head.appendChild(style);
};

const getStudioFinnTime = (message?: ChatMsg) => {
  const date = new Date(message?.createdAt || Date.now());
  return date.toLocaleTimeString('pt-BR', { hour: '2-digit', minute: '2-digit' });
};

function StudioFinnAvatar({ active = false, size = 'md', ripple = false }: { active?: boolean; size?: 'sm' | 'md' | 'lg'; ripple?: boolean }) {
  const box = size === 'lg' ? 'h-12 w-12 rounded-[18px]' : size === 'sm' ? 'h-7 w-7 rounded-xl' : 'h-8 w-8 rounded-xl';
  const icon = size === 'lg' ? 'h-6 w-6' : 'h-4 w-4';
  return (
    <span className="relative inline-flex shrink-0 items-center justify-center">
      {ripple && (
        <>
          <span className={cn('studio-finn-ripple absolute inset-0 rounded-[18px] bg-emerald-500/25', box)} />
          <span className={cn('studio-finn-ripple absolute inset-0 rounded-[18px] bg-emerald-500/20', box)} style={{ animationDelay: '0.9s' }} />
        </>
      )}
      <span
        className={cn(
          'relative inline-flex shrink-0 items-center justify-center overflow-hidden border shadow-sm',
          box,
          active || ripple
            ? 'border-emerald-300/70 bg-gradient-to-br from-emerald-500 to-emerald-600 text-white shadow-emerald-500/25 dark:border-emerald-400/20'
            : 'border-zinc-200 bg-zinc-950 text-white dark:border-white/[0.08] dark:bg-zinc-100 dark:text-zinc-950',
        )}
      >
        <span className="absolute inset-0 bg-[radial-gradient(circle_at_30%_20%,rgba(255,255,255,0.38),transparent_38%)]" />
        <Sparkles className={cn('relative', icon, active && 'animate-pulse')} />
        {active && <span className="absolute right-1 top-1 h-1.5 w-1.5 rounded-full bg-emerald-100 ring-2 ring-emerald-500" />}
      </span>
    </span>
  );
}

// User bubble avatar — real account initial (matches AccountMenu), not a literal "EU".
function StudioFinnUserAvatar({ email }: { email?: string }) {
  const initial = (email?.trim()?.[0] || 'U').toUpperCase();
  return (
    <span
      className="mt-0.5 flex h-7 w-7 shrink-0 items-center justify-center rounded-full bg-zinc-900 text-[11px] font-bold text-white ring-1 ring-zinc-200 dark:bg-zinc-100 dark:text-zinc-950 dark:ring-white/[0.08]"
      style={DISPLAY}
      title={email || 'Você'}
    >
      {initial}
    </span>
  );
}

/* Conversation history panel — slides in from the right, overlaying the
   Ajustes inspector so the user can jump between past Finn Studio chats. */
function StudioFinnHistoryPanel({
  open,
  conversations,
  activeId,
  onSelect,
  onDelete,
  onNew,
  onClose,
}: {
  open: boolean;
  conversations: StudioFinnConversation[];
  activeId: string | null;
  onSelect: (id: string) => void;
  onDelete: (id: string) => void;
  onNew: () => void;
  onClose: () => void;
}) {
  return (
    <AnimatePresence>
      {open && (
        <>
          <motion.div
            initial={{ opacity: 0 }}
            animate={{ opacity: 1 }}
            exit={{ opacity: 0 }}
            onClick={onClose}
            className="absolute inset-0 z-40 bg-black/20 dark:bg-black/40"
          />
          <motion.aside
            initial={{ x: '100%' }}
            animate={{ x: 0 }}
            exit={{ x: '100%' }}
            transition={{ type: 'spring', stiffness: 420, damping: 40 }}
            className="absolute right-0 top-0 bottom-0 z-50 flex w-[300px] max-w-[85vw] flex-col border-l border-zinc-200 bg-white shadow-2xl dark:border-white/[0.08] dark:bg-[#0e0e11]"
          >
            <div className="flex items-center justify-between gap-2 border-b border-zinc-100 px-4 py-3 dark:border-white/[0.07]">
              <div className="flex items-center gap-2">
                <Clock className="h-4 w-4 text-zinc-400" />
                <p className="text-[13px] font-bold text-zinc-950 dark:text-zinc-50" style={DISPLAY}>Histórico</p>
                <span className="rounded-md bg-zinc-100 px-1.5 py-0.5 text-[10px] font-semibold tabular-nums text-zinc-500 dark:bg-white/[0.06] dark:text-zinc-400">
                  {conversations.length}
                </span>
              </div>
              <button
                type="button"
                onClick={onClose}
                title="Fechar histórico"
                className="flex h-7 w-7 items-center justify-center rounded-lg text-zinc-400 transition-colors hover:bg-zinc-100 hover:text-zinc-700 dark:hover:bg-white/[0.06] dark:hover:text-zinc-200"
              >
                <X className="h-4 w-4" />
              </button>
            </div>

            <div className="border-b border-zinc-100 p-2.5 dark:border-white/[0.07]">
              <button
                type="button"
                onClick={onNew}
                className="flex w-full items-center justify-center gap-1.5 rounded-xl border border-zinc-200 bg-white px-3 py-2 text-[12px] font-semibold text-zinc-700 transition-colors hover:border-emerald-300 hover:bg-emerald-50/50 hover:text-emerald-700 dark:border-white/[0.08] dark:bg-white/[0.03] dark:text-zinc-200 dark:hover:border-emerald-500/30 dark:hover:bg-emerald-500/10 dark:hover:text-emerald-300"
              >
                <Plus className="h-3.5 w-3.5" />
                Nova conversa
              </button>
            </div>

            <div className="flex-1 overflow-y-auto p-2">
              {conversations.length === 0 ? (
                <div className="flex flex-col items-center justify-center px-4 py-12 text-center">
                  <span className="flex h-10 w-10 items-center justify-center rounded-2xl bg-zinc-100 dark:bg-white/[0.05]">
                    <Clock className="h-5 w-5 text-zinc-400" />
                  </span>
                  <p className="mt-3 text-[12px] font-medium text-zinc-500 dark:text-zinc-400">Nenhuma conversa ainda</p>
                  <p className="mt-1 text-[11px] text-zinc-400 dark:text-zinc-500">Suas conversas com o Finn aparecem aqui.</p>
                </div>
              ) : (
                <div className="space-y-1">
                  {conversations.map((conv) => {
                    const isActive = conv.id === activeId;
                    return (
                      <div
                        key={conv.id}
                        className={cn(
                          'group/conv relative flex cursor-pointer items-start gap-2.5 rounded-xl px-2.5 py-2 transition-colors',
                          isActive
                            ? 'bg-emerald-50 dark:bg-emerald-500/10'
                            : 'hover:bg-zinc-50 dark:hover:bg-white/[0.04]',
                        )}
                        onClick={() => onSelect(conv.id)}
                      >
                        <span className={cn(
                          'mt-0.5 flex h-6 w-6 shrink-0 items-center justify-center rounded-lg',
                          isActive ? 'bg-emerald-500 text-white' : 'bg-zinc-100 text-zinc-400 dark:bg-white/[0.06] dark:text-zinc-400',
                        )}>
                          <Sparkles className="h-3 w-3" />
                        </span>
                        <div className="min-w-0 flex-1">
                          <p className={cn(
                            'truncate text-[12px] font-medium',
                            isActive ? 'text-emerald-900 dark:text-emerald-200' : 'text-zinc-700 dark:text-zinc-200',
                          )}>
                            {conv.title}
                          </p>
                          <p className="mt-0.5 text-[10px] text-zinc-400 dark:text-zinc-500">
                            {new Date(conv.updatedAt).toLocaleDateString('pt-BR', { day: '2-digit', month: 'short' })} · {conv.messages.length} msgs
                          </p>
                        </div>
                        <button
                          type="button"
                          onClick={(e) => { e.stopPropagation(); onDelete(conv.id); }}
                          title="Excluir conversa"
                          className="flex h-6 w-6 shrink-0 items-center justify-center rounded-md text-zinc-400 opacity-0 transition-all hover:bg-rose-50 hover:text-rose-500 group-hover/conv:opacity-100 dark:hover:bg-rose-500/10"
                        >
                          <Trash2 className="h-3 w-3" />
                        </button>
                      </div>
                    );
                  })}
                </div>
              )}
            </div>
          </motion.aside>
        </>
      )}
    </AnimatePresence>
  );
}

/* Live generation panel rendered inside the chat. Renders the REAL
   GenerationCard (single source of truth shared with the canvas) so the
   creative shows up at the user's chosen aspect ratio, with the normal
   loading process, and — once done — the exact same actions (open, download,
   favorite, retry, delete) as the external canvas card. The same assets keep
   resolving on the canvas if the chat is closed. */
function StudioFinnLivePreview({
  assets,
  onOpen,
  onDelete,
  onToggleFav,
  onRetry,
}: {
  assets: Asset[];
  onOpen: (asset: Asset) => void;
  onDelete: (id: string) => void;
  onToggleFav: (id: string) => void;
  onRetry: (asset: Asset) => void;
}) {
  if (assets.length === 0) return null;
  const generating = assets.filter((a) => a.state === 'generating').length;
  const done = assets.filter((a) => a.state === 'done').length;
  const kind = assets[0]?.kind ?? 'image';
  // Wide formats (16:9) read better one-per-row; square/vertical go two-up.
  const wide = assets[0]?.ratio === '16:9';
  return (
    <motion.div
      layout
      initial={{ opacity: 0, y: 8 }}
      animate={{ opacity: 1, y: 0 }}
      className="overflow-hidden rounded-3xl border border-zinc-200 bg-white shadow-sm dark:border-white/[0.08] dark:bg-[#121215]"
    >
      <div className="flex items-center justify-between gap-3 border-b border-zinc-100 bg-zinc-50/80 px-4 py-3 dark:border-white/[0.06] dark:bg-white/[0.025]">
        <div className="flex min-w-0 items-center gap-2.5">
          <span className={cn(
            'flex h-7 w-7 shrink-0 items-center justify-center rounded-lg',
            generating > 0 ? 'bg-gradient-to-br from-emerald-500 to-emerald-600' : 'bg-zinc-900 dark:bg-zinc-100',
          )}>
            {generating > 0 ? (
              <motion.span animate={{ rotate: 360 }} transition={{ repeat: Infinity, duration: 1, ease: 'linear' }} className="inline-flex">
                {kind === 'video' ? <Video className="h-3.5 w-3.5 text-white" /> : <ImageIcon className="h-3.5 w-3.5 text-white" />}
              </motion.span>
            ) : (
              kind === 'video'
                ? <Video className="h-3.5 w-3.5 text-white dark:text-zinc-900" />
                : <ImageIcon className="h-3.5 w-3.5 text-white dark:text-zinc-900" />
            )}
          </span>
          <div className="min-w-0">
            <p className="text-[12.5px] font-bold text-zinc-950 dark:text-zinc-50" style={DISPLAY}>
              {generating > 0 ? `Gerando ${kind === 'video' ? 'vídeo' : 'imagem'}…` : 'Criativo pronto'}
            </p>
            <p className="mt-0.5 truncate text-[11px] text-zinc-500 dark:text-zinc-500">
              {assets[0]?.model} · {assets[0]?.ratio} · também no canvas
            </p>
          </div>
        </div>
        <span
          className={cn(
            'inline-flex h-6 shrink-0 items-center gap-1 rounded-full border px-2 text-[10px] font-semibold tabular-nums',
            generating > 0
              ? 'border-zinc-200 bg-white text-zinc-500 dark:border-white/[0.08] dark:bg-white/[0.04] dark:text-zinc-300'
              : 'border-emerald-200 bg-emerald-50 text-emerald-700 dark:border-emerald-500/20 dark:bg-emerald-500/10 dark:text-emerald-300',
          )}
        >
          {generating > 0 ? <><RefreshCw className="h-2.5 w-2.5 animate-spin" />{generating} gerando</> : <><Check className="h-2.5 w-2.5" />{done} pronto{done > 1 ? 's' : ''}</>}
        </span>
      </div>
      <div className={cn('grid gap-2.5 p-3', wide ? 'grid-cols-1' : assets.length === 1 ? 'grid-cols-1 sm:max-w-[280px]' : 'grid-cols-2')}>
        {assets.map((asset) => (
          <GenerationCard
            key={asset.id}
            asset={asset}
            onOpen={() => asset.state === 'done' && onOpen(asset)}
            onDelete={() => onDelete(asset.id)}
            onToggleFav={asset.state === 'done' ? () => onToggleFav(asset.id) : undefined}
            onRetry={() => onRetry(asset)}
          />
        ))}
      </div>
    </motion.div>
  );
}

function StudioFinnActivityLine({
  active,
  mode,
  steps,
}: {
  active: boolean;
  mode: StudioFinnStreamMode;
  steps: WorklogStep[];
}) {
  if (!active) return null;
  const current = [...steps].reverse().find((step) => step.status === 'active') || steps[steps.length - 1];
  const detail = current?.label || (mode === 'generation' ? 'Preparando criativo' : 'Gerando resposta');
  return (
    <span className="inline-flex min-w-0 items-center gap-1.5 rounded-md px-1 py-0.5 text-[11.5px] leading-none text-zinc-400">
      <motion.span
        animate={{ scale: [1, 1.18, 1], opacity: [0.7, 1, 0.7] }}
        transition={{ repeat: Infinity, duration: 1.4, ease: 'easeInOut' }}
        className="inline-flex shrink-0"
      >
        <Sparkles className="h-3 w-3 text-emerald-500 dark:text-emerald-400" />
      </motion.span>
      <span className="studio-finn-shimmer shrink-0 font-medium">Pensando</span>
      <span className="h-1 w-1 shrink-0 rounded-full bg-zinc-300 dark:bg-zinc-700" />
      <span className="studio-finn-shimmer min-w-0 truncate font-medium">{detail}</span>
    </span>
  );
}

function StudioFinnEmptyState({
  onPick,
}: {
  onPick: (value: string) => void;
}) {
  return (
    <motion.div
      initial={{ opacity: 0, y: 10 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: 0.4, ease: [0.16, 1, 0.3, 1] }}
      className="mx-auto flex max-w-[540px] flex-col items-center justify-center px-4 py-12 text-center"
    >
      <StudioFinnAvatar size="lg" ripple />
      <h3 className="mt-5 text-[19px] font-bold tracking-tight text-zinc-950 dark:text-zinc-50" style={DISPLAY}>
        Olá! Sou o Finn Studio
      </h3>
      <p className="mt-1.5 max-w-[440px] text-[13px] leading-relaxed text-zinc-500 dark:text-zinc-400">
        Canal criativo do Studio. Converso com contexto, leio o canvas e gero imagem ou vídeo — você acompanha cada etapa do raciocínio até o criativo ficar pronto.
      </p>
      <div className="mt-6 grid w-full grid-cols-1 gap-2 sm:grid-cols-2">
        {STUDIO_FINN_QUICK_ACTIONS.map((item, i) => (
          <motion.button
            key={item}
            type="button"
            initial={{ opacity: 0, y: 8 }}
            animate={{ opacity: 1, y: 0 }}
            transition={{ delay: 0.12 + i * 0.06, duration: 0.32, ease: [0.16, 1, 0.3, 1] }}
            onClick={() => onPick(item)}
            className="group rounded-2xl border border-zinc-200 bg-white px-3.5 py-3 text-left text-[12px] font-medium text-zinc-700 shadow-sm transition-all hover:-translate-y-0.5 hover:border-emerald-300/60 hover:bg-zinc-50 hover:shadow-md dark:border-white/[0.09] dark:bg-white/[0.045] dark:text-zinc-200 dark:shadow-[0_4px_20px_-8px_rgba(0,0,0,0.5)] dark:hover:border-emerald-500/30 dark:hover:bg-white/[0.07]"
          >
            <span className="flex items-center justify-between gap-3">
              <span className="flex min-w-0 items-center gap-2.5">
                <span className="flex h-6 w-6 shrink-0 items-center justify-center rounded-lg bg-emerald-50 text-emerald-600 transition-colors group-hover:bg-emerald-100 dark:bg-emerald-500/10 dark:text-emerald-400 dark:group-hover:bg-emerald-500/20">
                  <Sparkles className="h-3 w-3" />
                </span>
                <span className="truncate">{item}</span>
              </span>
              <ArrowRight className="h-3.5 w-3.5 shrink-0 text-zinc-400 transition group-hover:translate-x-0.5 group-hover:text-emerald-600 dark:group-hover:text-emerald-400" />
            </span>
          </motion.button>
        ))}
      </div>
    </motion.div>
  );
}

const formatStudioFinnElapsed = (ms: number) => {
  const seconds = Math.max(0, Math.floor(ms / 1000));
  if (seconds < 60) return `${seconds}s`;
  const minutes = Math.floor(seconds / 60);
  return `${minutes}m ${String(seconds % 60).padStart(2, '0')}s`;
};

function useStudioFinnElapsed(active: boolean) {
  const [elapsed, setElapsed] = useState(0);

  useEffect(() => {
    if (!active) return undefined;
    const startedAt = Date.now();
    setElapsed(0);
    const timer = window.setInterval(() => setElapsed(Date.now() - startedAt), 1000);
    return () => window.clearInterval(timer);
  }, [active]);

  return elapsed;
}

function StudioFinnTypingDots() {
  return (
    <span className="inline-flex items-center gap-0.5" aria-hidden="true">
      {[0, 1, 2].map((i) => (
        <span
          key={i}
          className="studio-finn-thinking-dot h-1 w-1 rounded-full bg-emerald-500/80 dark:bg-emerald-400/90"
          style={{ animationDelay: `${i * 0.16}s` }}
        />
      ))}
    </span>
  );
}

function StudioFinnReasoningStep({
  step,
  isLast,
  compact = false,
}: {
  step: WorklogStep;
  isLast: boolean;
  compact?: boolean;
}) {
  const Icon = step.icon;
  const isActive = step.status === 'active';
  const isDone = step.status === 'done';
  const isError = step.status === 'error';
  const mutedDetail = isActive && !step.detail
    ? 'Lendo contexto do Studio, historico e canvas para continuar sem perder o fio.'
    : step.detail;

  return (
    <motion.div
      layout="position"
      initial={{ opacity: 0, y: 8 }}
      animate={{ opacity: 1, y: 0 }}
      exit={{ opacity: 0, y: -4 }}
      transition={{ duration: 0.22, ease: [0.16, 1, 0.3, 1] }}
      className="relative flex gap-3"
    >
      <div className="flex w-7 shrink-0 flex-col items-center pt-0.5">
        <span
          className={cn(
            'relative z-10 flex h-7 w-7 items-center justify-center rounded-full border transition-colors',
            isDone
              ? 'border-emerald-500 bg-emerald-500 text-white shadow-[0_0_0_4px_rgba(16,185,129,0.08)] dark:text-zinc-950'
              : isError
                ? 'border-rose-500/30 bg-rose-500/10 text-rose-500'
                : 'border-zinc-300 bg-white text-zinc-500 dark:border-white/[0.16] dark:bg-white/[0.05] dark:text-zinc-300',
          )}
        >
          {isDone ? (
            <Check className="h-3.5 w-3.5" />
          ) : isError ? (
            <X className="h-3.5 w-3.5" />
          ) : (
            <motion.span
              className="inline-flex"
              animate={isActive ? { rotate: 360 } : undefined}
              transition={isActive ? { repeat: Infinity, duration: 1.2, ease: 'linear' } : undefined}
            >
              <Icon className="h-3.5 w-3.5" />
            </motion.span>
          )}
        </span>
        {!isLast && (
          <span
            className={cn(
              'relative my-1 min-h-[44px] w-px flex-1 overflow-hidden bg-zinc-200 dark:bg-white/[0.09]',
              isActive && 'studio-finn-rail-flow',
            )}
          />
        )}
      </div>

      <div className={cn('min-w-0 flex-1', compact ? 'pb-3' : 'pb-4')}>
        <div className="flex min-h-7 items-center gap-2">
          <p
            className={cn(
              'text-[12.5px] font-semibold transition-colors',
              isActive ? 'text-zinc-900 dark:text-zinc-50' : 'text-zinc-600 dark:text-zinc-300',
              isError && 'text-rose-600 dark:text-rose-400',
            )}
          >
            {step.label}
          </p>
          {isActive && <StudioFinnTypingDots />}
          {isDone && (
            <span className="rounded-full bg-emerald-50 px-1.5 py-0.5 text-[9.5px] font-semibold uppercase tracking-wide text-emerald-700 dark:bg-emerald-500/10 dark:text-emerald-300">
              ok
            </span>
          )}
        </div>

        <motion.div layout="position" className="min-h-[44px]">
          {mutedDetail ? (
            <p
              className={cn(
                'whitespace-pre-wrap text-[12px] leading-relaxed',
                isActive ? 'text-zinc-500 dark:text-zinc-400' : 'text-zinc-400 dark:text-zinc-500',
              )}
            >
              {mutedDetail}
              {isActive && <span className="studio-finn-caret ml-0.5 inline-block h-3 w-[2px] align-middle bg-emerald-500 dark:bg-emerald-400" />}
            </p>
          ) : (
            <p className="text-[12px] leading-relaxed text-zinc-400 dark:text-zinc-500">
              Etapa concluida.
            </p>
          )}
        </motion.div>
      </div>
    </motion.div>
  );
}

// Visible reasoning — a transparent Chain-of-Thought trace (no card/bubble),
// rendered inline in the chat like Devin/Claude. Collapsible; the thinking
// text streams in muted gray with a thin timeline rail.
function StudioFinnThinkingPanel({
  steps,
  mode,
  active,
}: {
  steps: WorklogStep[];
  mode: StudioFinnStreamMode;
  active: boolean;
}) {
  const [collapsed, setCollapsed] = useState(false);
  const hasError = steps.some((step) => step.status === 'error');
  const elapsed = useStudioFinnElapsed(active);
  const displaySteps = steps.length > 0
    ? steps
    : active
      ? [{
          id: 'chat-context',
          label: mode === 'generation' ? 'Preparando o canvas' : 'Lendo contexto do Studio',
          icon: Search,
          status: 'active' as const,
          detail: mode === 'generation'
            ? 'Organizando pedido, historico e configuracoes antes de chamar o modelo.'
            : 'Consultando historico da conversa, biblioteca e canvas para responder com contexto.',
        }]
      : [];
  // Auto-collapse once the run finishes (keeps the chat clean, like "Thought for Ns").
  const wasActive = useRef(active);
  useEffect(() => {
    if (wasActive.current && !active) setCollapsed(true);
    if (active) setCollapsed(false);
    wasActive.current = active;
  }, [active]);

  const headLabel = active
    ? (mode === 'generation' ? `Pensando por ${formatStudioFinnElapsed(elapsed)}` : `Raciocinando por ${formatStudioFinnElapsed(elapsed)}`)
    : hasError ? 'Raciocínio interrompido' : `Raciocínio · ${steps.length} ${steps.length === 1 ? 'etapa' : 'etapas'}`;

  return (
    <motion.div
      layout
      initial={{ opacity: 0, y: 6 }}
      animate={{ opacity: 1, y: 0 }}
      className="pl-1"
    >
      {/* header line — minimal, no box */}
      <button
        type="button"
        onClick={() => setCollapsed((c) => !c)}
        className="group/th flex items-center gap-2 py-1 text-[12px] transition-colors"
      >
        {active ? (
          <motion.span
            animate={{ scale: [1, 1.18, 1], opacity: [0.7, 1, 0.7] }}
            transition={{ repeat: Infinity, duration: 1.4, ease: 'easeInOut' }}
            className="inline-flex"
          >
            <Sparkles className="h-3.5 w-3.5 text-emerald-500 dark:text-emerald-400" />
          </motion.span>
        ) : hasError ? (
          <X className="h-3.5 w-3.5 text-rose-500" />
        ) : (
          <Check className="h-3.5 w-3.5 text-emerald-500 dark:text-emerald-400" />
        )}
        <span className={cn('font-medium', active ? 'studio-finn-shimmer' : 'text-zinc-500 dark:text-zinc-400')}>
          {headLabel}
        </span>
        {active && <StudioFinnTypingDots />}
        <ChevronDown className={cn('h-3.5 w-3.5 text-zinc-400 transition-transform', collapsed ? '-rotate-90' : '', 'opacity-0 group-hover/th:opacity-100')} />
      </button>

      <AnimatePresence initial={false}>
        {!collapsed && (
          <motion.div
            initial={{ height: 0, opacity: 0 }}
            animate={{ height: 'auto', opacity: 1 }}
            exit={{ height: 0, opacity: 0 }}
            transition={{ duration: 0.22, ease: [0.16, 1, 0.3, 1] }}
            className="overflow-hidden"
          >
            {/* thin left rail holding the muted thinking text */}
            <div className="ml-[7px] min-h-[190px] border-l border-zinc-200 pl-4 pt-1 dark:border-white/[0.10]">
              {displaySteps.length === 0 ? (
                <p className="py-1 text-[12px] italic text-zinc-400 dark:text-zinc-500">Lendo seu pedido…</p>
              ) : (
                <div className="space-y-2.5 pb-1">
                  {displaySteps.map((step) => (
                    <div key={step.id} className="relative min-h-[76px] pb-3">
                      {/* node dot on the rail */}
                      <span
                        className={cn(
                          'absolute -left-[21px] top-[5px] h-2 w-2 rounded-full ring-2 ring-white dark:ring-[#0c0c0e]',
                          step.status === 'done'
                            ? 'bg-emerald-500'
                            : step.status === 'error'
                              ? 'bg-rose-500'
                              : 'bg-zinc-300 dark:bg-zinc-600',
                        )}
                      />
                      <p
                        className={cn(
                          'text-[12px] font-medium',
                          step.status === 'active' ? 'text-zinc-700 dark:text-zinc-200' : 'text-zinc-500 dark:text-zinc-400',
                        )}
                      >
                        {step.label}
                      </p>
                      {step.detail && (
                        <p className="mt-0.5 min-h-[44px] whitespace-pre-wrap text-[12px] leading-relaxed text-zinc-400 dark:text-zinc-500">
                          {step.detail}
                          {step.status === 'active' && (
                            <motion.span
                              className="ml-0.5 inline-block h-3 w-[2px] align-middle bg-zinc-400 dark:bg-zinc-500"
                              animate={{ opacity: [1, 0.2, 1] }}
                              transition={{ repeat: Infinity, duration: 0.9 }}
                            />
                          )}
                        </p>
                      )}
                    </div>
                  ))}
                </div>
              )}
            </div>
          </motion.div>
        )}
      </AnimatePresence>
    </motion.div>
  );
}

// Quick adjustment presets shown on a finished image card. Clicking runs the
// real improve-image flow on that asset (the backend edit pipeline).
const STUDIO_FINN_ADJUSTMENTS: Array<{ label: string; icon: LucideIcon; instruction: string }> = [
  { label: 'Ajustar', icon: Wand2, instruction: 'Ajuste e refine esta imagem mantendo o produto, melhore iluminação e nitidez premium' },
  { label: 'Fundo limpo', icon: Layers, instruction: 'Recrie esta imagem com fundo limpo premium, mantendo o produto principal e a composicao' },
  { label: 'Variar', icon: RefreshCw, instruction: 'Crie uma variação criativa desta imagem com outro enquadramento mantendo o produto' },
];

// The real GenerationCard(s) for the creatives this Finn message produced.
// Persisted via the message's assetRefs, so the card stays intact across
// history open/close and reloads — and Finn knows what it generated.
function StudioFinnAssetReferenceList({
  refs,
  assets,
  onOpen,
  onDelete,
  onToggleFav,
  onRetry,
  onAdjust,
  canAdjust,
}: {
  refs?: StudioFinnAssetRef[];
  assets: Asset[];
  onOpen: (asset: Asset) => void;
  onDelete: (id: string) => void;
  onToggleFav: (id: string) => void;
  onRetry: (asset: Asset) => void;
  onAdjust: (asset: Asset, instruction: string) => void;
  canAdjust: boolean;
}) {
  const linked = (refs || [])
    .map((ref) => {
      // Prefer the live asset (keeps progress/state in sync while generating).
      const live = assets.find((asset) =>
        asset.id === ref.assetId ||
        (ref.persistedId && asset.persistedId === ref.persistedId) ||
        (ref.url && asset.url === ref.url),
      );
      if (live) return live;
      if (!ref.url) return null;
      return {
        id: ref.assetId,
        persistedId: ref.persistedId,
        kind: ref.kind,
        state: ref.state,
        prompt: ref.prompt,
        model: ref.model,
        ratio: ref.ratio,
        tone: 0.5,
        progress: ref.state === 'done' ? 100 : 0,
        cost: 0,
        url: ref.url,
        sourceAssetId: ref.sourceAssetId,
        sourcePersistedId: ref.sourcePersistedId,
      } satisfies Asset;
    })
    .filter((asset): asset is Asset => Boolean(asset));

  if (!linked.length) return null;

  const wide = linked[0]?.ratio === '16:9';

  return (
    <div className="mt-3 space-y-2.5">
      <div className={cn('grid gap-2.5', wide ? 'grid-cols-1' : linked.length === 1 ? 'grid-cols-1 sm:max-w-[300px]' : 'grid-cols-2')}>
        {linked.slice(0, 4).map((asset) => (
          <div key={`${asset.id}-${asset.persistedId || 'local'}`} className="space-y-2">
            <GenerationCard
              asset={asset}
              onOpen={() => asset.state === 'done' && onOpen(asset)}
              onDelete={() => onDelete(asset.id)}
              onToggleFav={asset.state === 'done' ? () => onToggleFav(asset.id) : undefined}
              onRetry={() => onRetry(asset)}
            />
            {/* adjustment row — only for finished images */}
            {asset.state === 'done' && asset.kind === 'image' && (
              <div className="flex flex-wrap items-center gap-1.5">
                {STUDIO_FINN_ADJUSTMENTS.map((adj) => (
                  <button
                    key={adj.label}
                    type="button"
                    disabled={!canAdjust}
                    onClick={() => onAdjust(asset, adj.instruction)}
                    title={canAdjust ? adj.label : 'Aguarde o Finn terminar'}
                    className="inline-flex items-center gap-1 rounded-lg border border-zinc-200 bg-white px-2 py-1 text-[10.5px] font-medium text-zinc-600 transition-colors hover:border-emerald-300/60 hover:bg-emerald-50/60 hover:text-emerald-700 disabled:cursor-not-allowed disabled:opacity-40 dark:border-white/[0.08] dark:bg-white/[0.03] dark:text-zinc-300 dark:hover:border-emerald-500/30 dark:hover:bg-emerald-500/10 dark:hover:text-emerald-300"
                  >
                    <adj.icon className="h-3 w-3" />
                    {adj.label}
                  </button>
                ))}
              </div>
            )}
          </div>
        ))}
      </div>
      <p className="flex items-center gap-1.5 text-[10.5px] text-zinc-400 dark:text-zinc-500">
        <Check className="h-3 w-3 text-emerald-500" />
        {linked.some((a) => a.persistedId) ? 'Salvo na galeria · ' : ''}Peça um ajuste ou diga &quot;altera essa&quot; que eu trabalho em cima dela.
      </p>
    </div>
  );
}

function StudioFinnBubble({
  message,
  isLast,
  isActive,
  mode,
  steps,
  assets,
  userEmail,
  copied,
  canAdjust,
  onCopy,
  onUseAsPrompt,
  onOpenAsset,
  onDeleteAsset,
  onToggleFavAsset,
  onRetryAsset,
  onAdjustAsset,
}: {
  message: ChatMsg;
  isLast: boolean;
  isActive: boolean;
  mode: StudioFinnStreamMode;
  steps: WorklogStep[];
  assets: Asset[];
  userEmail?: string;
  copied: boolean;
  canAdjust: boolean;
  onCopy: (id: string, text: string) => void;
  onUseAsPrompt: (text: string) => void;
  onOpenAsset: (asset: Asset) => void;
  onDeleteAsset: (id: string) => void;
  onToggleFavAsset: (id: string) => void;
  onRetryAsset: (asset: Asset) => void;
  onAdjustAsset: (asset: Asset, instruction: string) => void;
}) {
  const isUser = message.role === 'user';
  if (isUser) {
    return (
      <motion.div
        initial={{ opacity: 0, y: 8 }}
        animate={{ opacity: 1, y: 0 }}
        className="group flex justify-end gap-2"
      >
        <div className="flex max-w-[78%] flex-col items-end">
          <div className="whitespace-pre-wrap break-words rounded-2xl rounded-tr-md bg-zinc-900 px-3.5 py-2.5 text-[13.5px] leading-[1.55] text-white shadow-sm dark:bg-zinc-100 dark:text-zinc-950">
            {message.content}
          </div>
          <div className="mt-1 flex items-center justify-end gap-1.5 opacity-0 transition group-hover:opacity-100">
            <span className="text-[10px] tabular-nums text-zinc-400">{getStudioFinnTime(message)}</span>
            <button
              type="button"
              onClick={() => onCopy(message.id, message.content)}
              className="inline-flex items-center gap-1 rounded-md px-1.5 py-1 text-[10px] font-medium text-zinc-400 transition-colors hover:bg-zinc-100 hover:text-zinc-900 dark:hover:bg-white/[0.06] dark:hover:text-zinc-100"
              title="Copiar"
            >
              {copied ? <Check className="h-3 w-3 text-emerald-500" /> : <Copy className="h-3 w-3" />}
            </button>
          </div>
        </div>
        <StudioFinnUserAvatar email={userEmail} />
      </motion.div>
    );
  }

  return (
    <motion.div
      initial={{ opacity: 0, y: 8 }}
      animate={{ opacity: 1, y: 0 }}
      className="group flex gap-3"
    >
      <StudioFinnAvatar active={message.streaming || (isLast && isActive)} />
      <div className="min-w-0 flex-1 space-y-2">
        <div className="flex min-w-0 items-center gap-2">
          <span className="text-[12px] font-semibold text-zinc-800 dark:text-zinc-200">Finn Studio</span>
          <StudioFinnActivityLine active={Boolean(message.streaming || (isLast && isActive))} mode={mode} steps={steps} />
          <span className="text-[10px] tabular-nums text-zinc-400 opacity-0 transition group-hover:opacity-100">{getStudioFinnTime(message)}</span>
        </div>
        <div className="max-w-[88%] text-[13.5px] leading-[1.65] text-zinc-700 dark:text-zinc-200">
          {message.content ? (
            <FinnMessageContent text={message.content} />
          ) : (
            <span className="inline-flex items-center gap-1.5 text-zinc-400">
              {[0, 1, 2].map((dot) => (
                <motion.span
                  key={dot}
                  className="h-1.5 w-1.5 rounded-full bg-current"
                  animate={{ opacity: [0.25, 1, 0.25] }}
                  transition={{ repeat: Infinity, duration: 1.1, delay: dot * 0.18 }}
                />
              ))}
            </span>
          )}
        </div>
        <StudioFinnAssetReferenceList
          refs={message.assetRefs}
          assets={assets}
          canAdjust={canAdjust}
          onOpen={onOpenAsset}
          onDelete={onDeleteAsset}
          onToggleFav={onToggleFavAsset}
          onRetry={onRetryAsset}
          onAdjust={onAdjustAsset}
        />
        {!message.streaming && message.content && (
          <div className="flex items-center gap-1 pt-0.5 opacity-0 transition group-hover:opacity-100">
            <button
              type="button"
              onClick={() => onCopy(message.id, message.content)}
              className="inline-flex items-center gap-1 rounded-md px-1.5 py-1 text-[10.5px] font-medium text-zinc-500 transition-colors hover:bg-zinc-100 hover:text-zinc-900 dark:hover:bg-white/[0.06] dark:hover:text-white"
              title="Copiar"
            >
              {copied ? <Check className="h-3.5 w-3.5 text-emerald-500" /> : <Copy className="h-3.5 w-3.5" />}
              {copied ? 'Copiado' : 'Copiar'}
            </button>
            <button
              type="button"
              onClick={() => onUseAsPrompt(message.content)}
              className="inline-flex items-center gap-1 rounded-md px-1.5 py-1 text-[10.5px] font-medium text-zinc-500 transition-colors hover:bg-emerald-50 hover:text-emerald-700 dark:hover:bg-emerald-500/10 dark:hover:text-emerald-300"
              title="Usar no composer"
            >
              <Wand2 className="h-3.5 w-3.5" />
              Usar como prompt
            </button>
          </div>
        )}
      </div>
    </motion.div>
  );
}

const _FinnChat = function FinnChat({
  open, onClose, demoMode, contextPrompt, contextRatio, contextKind, onApplyPrompt,
}: {
  open: boolean;
  onClose: () => void;
  demoMode: boolean;
  contextPrompt: string;
  contextRatio: string;
  contextKind: AssetKind;
  onApplyPrompt: (p: string) => void;
}) {
  const [messages, setMessages] = useState<ChatMsg[]>([]);
  const [input, setInput] = useState('');
  const [streaming, setStreaming] = useState(false);
  const [copied, setCopied] = useState<string | null>(null);
  const scrollRef = useRef<HTMLDivElement>(null);
  const esRef = useRef<EventSource | null>(null);
  const demoIdx = useRef(0);

  const scrollToBottom = useCallback(() => {
    requestAnimationFrame(() => {
      if (scrollRef.current) scrollRef.current.scrollTop = scrollRef.current.scrollHeight;
    });
  }, []);

  useEffect(() => { scrollToBottom(); }, [messages, scrollToBottom]);

  // Cleanup SSE on unmount.
  useEffect(() => () => { esRef.current?.close(); }, []);

  const sendMessage = useCallback(async (text: string) => {
    if (!text.trim() || streaming) return;

    const userMsg: ChatMsg = { id: `u-${Date.now()}`, role: 'user', content: text.trim() };
    const aId = `a-${Date.now()}`;
    const assistantMsg: ChatMsg = { id: aId, role: 'assistant', content: '', streaming: true };
    setMessages((prev) => [...prev, userMsg, assistantMsg]);
    setInput('');
    setStreaming(true);

    if (demoMode || !hasActiveCompany()) {
      const demoText = FINN_DEMO_RESPONSES[demoIdx.current % FINN_DEMO_RESPONSES.length];
      demoIdx.current += 1;
      let i = 0;
      const tick = () => {
        i = Math.min(i + 4, demoText.length);
        setMessages((prev) => prev.map((m) => m.id === aId ? { ...m, content: demoText.slice(0, i) } : m));
        if (i < demoText.length) setTimeout(tick, 16);
        else {
          setMessages((prev) => prev.map((m) => m.id === aId ? { ...m, streaming: false } : m));
          setStreaming(false);
        }
      };
      setTimeout(tick, 480);
      return;
    }

    try {
      const history = messages
        .filter((m) => !m.streaming && m.content)
        .slice(-10)
        .map((m) => ({ role: m.role as 'user' | 'assistant', content: m.content }));

      const es = await aiStudioAPI.openBrainStream({
        message: text.trim(),
        goal: 'conversion',
        format: ratioToFormat(contextRatio),
        output: contextKind,
        briefing: contextPrompt || '',
        history,
        currentRoute: '/business/ads/ai-studio-v2',
      });

      esRef.current = es;
      let buffer = '';

      es.onmessage = (e: MessageEvent) => {
        try {
          const data = JSON.parse(e.data as string) as { delta?: string; done?: boolean; error?: string; message?: string };
          if (data.delta) {
            buffer += data.delta;
            setMessages((prev) => prev.map((m) => m.id === aId ? { ...m, content: buffer } : m));
          } else if (data.message && !buffer) {
            buffer = data.message;
            setMessages((prev) => prev.map((m) => m.id === aId ? { ...m, content: buffer } : m));
          }
          if (data.done || data.error) {
            es.close();
            esRef.current = null;
            setMessages((prev) => prev.map((m) => m.id === aId ? { ...m, streaming: false } : m));
            setStreaming(false);
          }
        } catch { /* ignore parse errors */ }
      };

      es.onerror = () => {
        es.close();
        esRef.current = null;
        const fallback = buffer || 'Não consegui conectar ao Finn. Tente novamente.';
        setMessages((prev) => prev.map((m) => m.id === aId ? { ...m, content: fallback, streaming: false } : m));
        setStreaming(false);
      };
    } catch {
      setMessages((prev) => prev.map((m) => m.id === aId ? {
        ...m, content: 'Erro ao chamar o Finn. Verifique a conexão.', streaming: false,
      } : m));
      setStreaming(false);
    }
  }, [streaming, messages, demoMode, contextPrompt, contextRatio, contextKind]);

  const handleKeyDown = useCallback((e: React.KeyboardEvent<HTMLTextAreaElement>) => {
    if (e.key === 'Enter' && !e.shiftKey) { e.preventDefault(); void sendMessage(input); }
  }, [input, sendMessage]);

  const handleCopy = useCallback((id: string, text: string) => {
    navigator.clipboard.writeText(text).then(() => {
      setCopied(id);
      setTimeout(() => setCopied(null), 1600);
    });
  }, []);

  const isEmpty = messages.length === 0;

  return (
    <AnimatePresence>
      {open && (
        <motion.aside
          initial={{ opacity: 0, x: 40 }}
          animate={{ opacity: 1, x: 0 }}
          exit={{ opacity: 0, x: 40 }}
          transition={{ type: 'spring', stiffness: 420, damping: 38 }}
          className="w-[300px] flex-shrink-0 border-l border-zinc-200 dark:border-white/[0.06] bg-white dark:bg-[#0b0b0d] flex flex-col overflow-hidden"
        >
          {/* header */}
          <div className="px-3.5 py-3 border-b border-zinc-100 dark:border-white/[0.05] flex items-center gap-2.5 flex-shrink-0 bg-gradient-to-r from-emerald-50/60 dark:from-emerald-950/20 to-transparent">
            <div className="w-7 h-7 rounded-lg bg-emerald-600 dark:bg-emerald-500 flex items-center justify-center flex-shrink-0 shadow-sm">
              <Sparkles className="w-3.5 h-3.5 text-white" />
            </div>
            <div className="flex-1 min-w-0">
              <p className="text-[13px] font-bold text-zinc-900 dark:text-zinc-100 leading-none flex items-center gap-1.5" style={DISPLAY}>
                Finn
                <span className="w-1.5 h-1.5 rounded-full bg-emerald-500 animate-pulse inline-block" />
              </p>
              <p className="text-[10px] text-emerald-600/70 dark:text-emerald-400/70 mt-0.5">Assistente criativo · IA</p>
            </div>
            {demoMode && (
              <span className="px-1.5 py-0.5 rounded bg-zinc-100 dark:bg-white/[0.06] text-[9px] font-semibold text-zinc-400 uppercase tracking-wide flex-shrink-0">Demo</span>
            )}
            {messages.length > 0 && (
              <button
                onClick={() => setMessages([])}
                title="Nova conversa"
                className="w-6 h-6 rounded-md flex items-center justify-center text-zinc-400 hover:text-zinc-600 dark:hover:text-zinc-200 hover:bg-zinc-100 dark:hover:bg-white/[0.06] transition-colors flex-shrink-0"
              >
                <Plus className="w-3.5 h-3.5" />
              </button>
            )}
            <button
              onClick={onClose}
              className="w-6 h-6 rounded-md flex items-center justify-center text-zinc-400 hover:text-zinc-600 dark:hover:text-zinc-200 hover:bg-zinc-100 dark:hover:bg-white/[0.06] transition-colors flex-shrink-0"
            >
              <X className="w-3.5 h-3.5" />
            </button>
          </div>

          {/* messages */}
          <div ref={scrollRef} className="flex-1 overflow-y-auto px-3 py-3 space-y-3 scroll-smooth">
            {isEmpty && (
              <div className="py-3 text-center">
                <div className="w-10 h-10 rounded-2xl bg-zinc-100 dark:bg-white/[0.06] flex items-center justify-center mx-auto mb-3">
                  <Sparkles className="w-5 h-5 text-zinc-400" />
                </div>
                <p className="text-[13px] font-bold text-zinc-900 dark:text-zinc-100 leading-snug" style={DISPLAY}>Olá! Sou o Finn.</p>
                <p className="text-[11.5px] text-zinc-500 dark:text-zinc-400 mt-1.5 leading-relaxed px-1">
                  Posso sugerir prompts, melhorar copy e responder dúvidas sobre criativos.
                </p>
                <div className="mt-4 space-y-1.5">
                  {FINN_SUGGESTIONS.map((s) => (
                    <button
                      key={s.label}
                      onClick={() => void sendMessage(s.msg)}
                      className="w-full text-left px-3 py-2 rounded-xl border border-zinc-200 dark:border-white/[0.08] bg-zinc-50 dark:bg-white/[0.02] hover:border-zinc-300 dark:hover:border-white/[0.14] hover:bg-white dark:hover:bg-white/[0.04] text-[11.5px] font-medium text-zinc-700 dark:text-zinc-300 transition-all flex items-center justify-between gap-2"
                    >
                      <span>{s.label}</span>
                      <ArrowRight className="w-3 h-3 text-zinc-400 flex-shrink-0" />
                    </button>
                  ))}
                </div>
              </div>
            )}

            {messages.map((msg) => (
              <div key={msg.id} className={cn('flex', msg.role === 'user' ? 'justify-end' : 'justify-start gap-2 items-start')}>
                {msg.role === 'assistant' && (
                  <div className="w-6 h-6 rounded-lg bg-zinc-900 dark:bg-zinc-100 flex items-center justify-center flex-shrink-0 mt-0.5">
                    <Sparkles className="w-3 h-3 text-white dark:text-zinc-900" />
                  </div>
                )}
                <div className="max-w-[87%] group/msg">
                  <div className={cn(
                    'px-3 py-2 text-[12.5px] leading-relaxed',
                    msg.role === 'user'
                      ? 'bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 rounded-2xl rounded-tr-sm'
                      : 'bg-zinc-100 dark:bg-white/[0.07] text-zinc-800 dark:text-zinc-200 rounded-2xl rounded-tl-sm',
                  )}>
                    {msg.content
                      ? <FinnMessageContent text={msg.content} />
                      : msg.streaming ? null : <span className="text-zinc-400">—</span>
                    }
                    {msg.streaming && (
                      <span className="inline-flex items-center gap-0.5 ml-1 align-middle">
                        {[0, 1, 2].map((i) => (
                          <motion.span
                            key={i}
                            className="w-1 h-1 rounded-full bg-zinc-400 dark:bg-zinc-500 inline-block"
                            animate={{ opacity: [0.3, 1, 0.3] }}
                            transition={{ repeat: Infinity, duration: 1.1, delay: i * 0.22 }}
                          />
                        ))}
                      </span>
                    )}
                  </div>
                  {msg.role === 'assistant' && !msg.streaming && msg.content && (
                    <div className="mt-1 flex items-center gap-1 opacity-0 group-hover/msg:opacity-100 transition-opacity">
                      <button
                        onClick={() => handleCopy(msg.id, msg.content)}
                        className="h-5 px-1.5 inline-flex items-center gap-1 rounded-md text-[10px] font-medium text-zinc-400 hover:text-zinc-600 dark:hover:text-zinc-200 hover:bg-zinc-100 dark:hover:bg-white/[0.06] transition-colors"
                      >
                        {copied === msg.id ? <Check className="w-2.5 h-2.5 text-emerald-600" /> : <Copy className="w-2.5 h-2.5" />}
                        {copied === msg.id ? 'Copiado' : 'Copiar'}
                      </button>
                      <button
                        onClick={() => { onApplyPrompt(msg.content); toast.success('Texto aplicado ao composer'); }}
                        className="h-5 px-1.5 inline-flex items-center gap-1 rounded-md text-[10px] font-medium text-zinc-400 hover:text-zinc-600 dark:hover:text-zinc-200 hover:bg-zinc-100 dark:hover:bg-white/[0.06] transition-colors"
                      >
                        <Wand2 className="w-2.5 h-2.5" /> Usar como prompt
                      </button>
                    </div>
                  )}
                </div>
              </div>
            ))}
          </div>

          {/* input */}
          <div className="flex-shrink-0 px-3 pb-3 pt-2 border-t border-zinc-100 dark:border-white/[0.05]">
            <div className={cn(
              'rounded-2xl border bg-zinc-50 dark:bg-white/[0.03] transition-colors',
              streaming ? 'border-zinc-200 dark:border-white/[0.06]' : 'border-zinc-200 dark:border-white/[0.08] focus-within:border-zinc-300 dark:focus-within:border-white/[0.16]',
            )}>
              <textarea
                value={input}
                onChange={(e) => setInput(e.target.value)}
                onKeyDown={handleKeyDown}
                placeholder={streaming ? 'Finn está respondendo…' : 'Pergunte ao Finn…'}
                rows={2}
                disabled={streaming}
                className="w-full resize-none bg-transparent px-3 pt-2.5 pb-1.5 text-[12.5px] leading-relaxed text-zinc-900 dark:text-zinc-100 placeholder-zinc-400 focus:outline-none disabled:cursor-not-allowed"
              />
              <div className="flex items-center justify-between px-2.5 pb-2">
                <span className="text-[9.5px] text-zinc-400">⏎ enviar · Shift+⏎ nova linha</span>
                <button
                  onClick={() => void sendMessage(input)}
                  disabled={!input.trim() || streaming}
                  className={cn(
                    'w-7 h-7 rounded-lg flex items-center justify-center transition-all',
                    input.trim() && !streaming
                      ? 'bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 hover:bg-zinc-800 dark:hover:bg-white active:scale-[0.96]'
                      : 'bg-zinc-100 dark:bg-white/[0.06] text-zinc-400 cursor-not-allowed',
                  )}
                >
                  {streaming
                    ? <RefreshCw className="w-3.5 h-3.5 animate-spin" />
                    : <ArrowRight className="w-3.5 h-3.5" />
                  }
                </button>
              </div>
            </div>
          </div>
        </motion.aside>
      )}
    </AnimatePresence>
  );
};

/* ───────────────────────────────────────────────────────
   Thinking UI — live agent worklog / reasoning trace
   Renders the streamed steps in the canvas, in the same place the
   generation cards appear. Specific to the Studio generation flow.
   ─────────────────────────────────────────────────────── */
function ThinkingTrace({ steps, active, expanded, onToggle }: {
  steps: WorklogStep[];
  active: boolean;
  expanded: boolean;
  onToggle: () => void;
}) {
  const hasReasoning = steps.some((s) => s.id === 'interpret');
  const elapsed = useStudioFinnElapsed(active);
  const displaySteps = steps.length > 0
    ? steps
    : active
      ? [{
          id: 'canvas-context',
          label: 'Preparando o Studio',
          icon: Search,
          status: 'active' as const,
          detail: 'Lendo briefing, modelo, formato e historico antes de iniciar.',
        }]
      : [];
  return (
    <motion.div
      layout="position"
      initial={{ opacity: 0, y: -8 }}
      animate={{ opacity: 1, y: 0 }}
      className="mb-4 rounded-2xl border border-zinc-200 dark:border-white/[0.08] bg-white dark:bg-[#101013] overflow-hidden"
    >
      {/* header */}
      <button onClick={onToggle} className="w-full flex items-center gap-2.5 px-4 py-3 text-left">
        <span className={cn('w-7 h-7 rounded-lg flex items-center justify-center flex-shrink-0', active ? 'bg-emerald-600 dark:bg-emerald-500' : 'bg-zinc-900 dark:bg-zinc-100')}>
          {active ? (
            <motion.span animate={{ rotate: 360 }} transition={{ repeat: Infinity, duration: 1, ease: 'linear' }} className="inline-flex">
              <Sparkles className="w-3.5 h-3.5 text-white" />
            </motion.span>
          ) : (
            <Check className="w-3.5 h-3.5 text-white dark:text-zinc-900" />
          )}
        </span>
        <div className="flex-1 min-w-0">
          <p className="text-[12.5px] font-bold text-zinc-900 dark:text-zinc-100" style={DISPLAY}>
            {active ? (hasReasoning ? 'Finn está pensando…' : 'Processando geração…') : (hasReasoning ? 'Raciocínio do Finn' : 'Geração processada')}
          </p>
          <p className="text-[10.5px] text-zinc-400">
            {active && <span className="sr-only">{formatStudioFinnElapsed(elapsed)}</span>}
            {active ? 'Estruturando seu pedido com precisão' : `${steps.length} ${steps.length === 1 ? 'etapa' : 'etapas'} · concluído`}
          </p>
        </div>
        <ChevronDown className={cn('w-4 h-4 text-zinc-400 transition-transform flex-shrink-0', expanded && 'rotate-180')} />
      </button>

      <AnimatePresence initial={false}>
        {expanded && (
          <motion.div
            initial={{ height: 0, opacity: 0 }}
            animate={{ height: 'auto', opacity: 1 }}
            exit={{ height: 0, opacity: 0 }}
            transition={{ duration: 0.2 }}
            className="overflow-hidden"
          >
            <div className="min-h-[190px] px-4 pb-4 pt-1">
              <AnimatePresence initial={false}>
                {displaySteps.map((step, index) => (
                  <StudioFinnReasoningStep
                    key={step.id}
                    step={step}
                    isLast={index === displaySteps.length - 1}
                    compact
                  />
                ))}
              </AnimatePresence>
            </div>
          </motion.div>
        )}
      </AnimatePresence>
    </motion.div>
  );
}

/* ───────────────────────────────────────────────────────
   Theme toggle (light / dark)
   ─────────────────────────────────────────────────────── */
function StudioFinnOverlay({
  open,
  active,
  messages,
  mode,
  steps,
  assets,
  liveAssets,
  userEmail,
  input,
  disabled,
  onInputChange,
  onSubmit,
  onNewChat,
  onClose,
  onOpenAsset,
  onDeleteAsset,
  onToggleFavAsset,
  onRetryAsset,
  onAdjustAsset,
  historyOpen,
  onToggleHistory,
}: {
  open: boolean;
  active: boolean;
  messages: ChatMsg[];
  mode: StudioFinnStreamMode;
  steps: WorklogStep[];
  assets: Asset[];
  liveAssets: Asset[];
  userEmail?: string;
  input: string;
  disabled: boolean;
  onInputChange: (value: string) => void;
  onSubmit: (opts?: { prompt?: string; referenceImages?: StudioReferenceImages }) => void;
  onNewChat: () => void;
  onClose: () => void;
  onOpenAsset: (asset: Asset) => void;
  onDeleteAsset: (id: string) => void;
  onToggleFavAsset: (id: string) => void;
  onRetryAsset: (asset: Asset) => void;
  onAdjustAsset: (asset: Asset, instruction: string) => void;
  historyOpen: boolean;
  onToggleHistory: () => void;
}) {
  const scrollRef = useRef<HTMLDivElement>(null);
  const inputRef = useRef<HTMLTextAreaElement>(null);
  const fileRef = useRef<HTMLInputElement>(null);
  const pinnedRef = useRef(true); // user is "pinned" to the bottom → auto-scroll allowed
  const [copiedId, setCopiedId] = useState<string | null>(null);
  // Images the user attaches so Finn can "read" them to build prompts (Studio
  // IA can interpret references). Frontend object URLs; cleaned up on remove.
  const [attached, setAttached] = useState<RefImage[]>([]);

  useEffect(() => {
    injectStudioFinnStyles();
  }, []);

  const addImages = useCallback((files: FileList | null) => {
    if (!files || files.length === 0) return;
    const imgs = Array.from(files).filter((f) => f.type.startsWith('image/'));
    if (imgs.length === 0) { toast.error('Selecione arquivos de imagem'); return; }
    const next = imgs.map((f) => ({
      id: `finn-ref-${Date.now()}-${Math.random().toString(36).slice(2, 7)}`,
      url: URL.createObjectURL(f),
      name: f.name,
      file: f,
      mimeType: f.type,
    }));
    setAttached((prev) => [...prev, ...next].slice(0, 4));
    toast.success(`${next.length} ${next.length === 1 ? 'imagem anexada' : 'imagens anexadas'}`);
  }, []);

  const removeImage = useCallback((id: string) => {
    setAttached((prev) => {
      const target = prev.find((r) => r.id === id);
      if (target) URL.revokeObjectURL(target.url);
      return prev.filter((r) => r.id !== id);
    });
  }, []);

  // Smart auto-scroll: only follow new content when the user is already near the
  // bottom. If they scrolled up to read, we don't yank them back down.
  const handleScroll = useCallback(() => {
    const el = scrollRef.current;
    if (!el) return;
    pinnedRef.current = el.scrollHeight - el.scrollTop - el.clientHeight < 120;
  }, []);

  useEffect(() => {
    if (!open || !pinnedRef.current) return;
    requestAnimationFrame(() => {
      if (scrollRef.current) scrollRef.current.scrollTop = scrollRef.current.scrollHeight;
    });
  }, [messages, steps, liveAssets, open]);

  // Re-pin to bottom whenever the overlay (re)opens.
  useEffect(() => {
    if (open) pinnedRef.current = true;
  }, [open]);

  if (!open) return null;

  const isGeneration = mode === 'generation';
  const title = active
    ? isGeneration ? 'Finn está pensando…' : 'Finn está respondendo…'
    : 'Finn Studio';
  const subtitle = 'Assistente criativo do Studio';

  const handleCopy = (id: string, text: string) => {
    if (!text.trim()) return;
    navigator.clipboard.writeText(text).then(() => {
      setCopiedId(id);
      window.setTimeout(() => setCopiedId((cur) => (cur === id ? null : cur)), 1600);
    });
  };

  const handleUseAsPrompt = (text: string) => {
    onInputChange(text);
    requestAnimationFrame(() => inputRef.current?.focus());
    toast.success('Texto aplicado ao composer');
  };

  const handleQuick = (value: string) => {
    onInputChange(value);
    requestAnimationFrame(() => inputRef.current?.focus());
  };

  const handleSubmit = async () => {
    let referenceImages: StudioReferenceImages | undefined;
    if (attached.length > 0) {
      try {
        referenceImages = await buildStudioReferenceImages(attached);
      } catch {
        toast.error('Nao consegui ler a imagem anexada');
        return;
      }
    }
    onSubmit({
      referenceImages,
      prompt: !input.trim() && referenceImages?.length
        ? 'Crie um criativo de produto premium usando as imagens anexadas como referencia visual obrigatoria.'
        : undefined,
    });
    // release attached image previews once the message is dispatched
    attached.forEach((img) => URL.revokeObjectURL(img.url));
    setAttached([]);
  };

  return (
    <AnimatePresence>
      <motion.div
        initial={{ opacity: 0 }}
        animate={{ opacity: 1 }}
        exit={{ opacity: 0 }}
        className="absolute inset-x-0 top-14 bottom-0 z-30 overflow-hidden bg-[radial-gradient(120%_80%_at_50%_-10%,rgba(16,185,129,0.06),transparent_45%),linear-gradient(to_bottom,rgba(250,250,250,0.94),rgba(244,244,245,0.92))] backdrop-blur-xl dark:bg-[radial-gradient(120%_80%_at_50%_-10%,rgba(16,185,129,0.07),transparent_42%),linear-gradient(to_bottom,rgba(6,6,7,0.94),rgba(6,6,7,0.90))]"
      >
        <div className="flex h-full items-start justify-center px-5 py-6">
          <motion.div
            initial={{ y: 24, scale: 0.98 }}
            animate={{ y: 0, scale: 1 }}
            exit={{ y: 16, scale: 0.98 }}
            transition={{ type: 'spring', stiffness: 360, damping: 34 }}
            className="flex h-full max-h-[calc(100vh-104px)] w-full max-w-5xl flex-col overflow-hidden rounded-[28px] border border-zinc-200/80 bg-white/96 shadow-[0_24px_80px_-28px_rgba(24,24,27,0.38)] ring-1 ring-white/80 dark:border-white/[0.09] dark:bg-[#0c0c0e]/97 dark:shadow-[0_32px_120px_-32px_rgba(0,0,0,0.85)] dark:ring-white/[0.05]"
          >
            <div className="relative flex items-center gap-3 border-b border-zinc-100 bg-white/90 px-4 py-3 backdrop-blur dark:border-white/[0.07] dark:bg-[#0e0e11]/95">
              <span className="pointer-events-none absolute inset-0 hidden dark:block dark:bg-gradient-to-b dark:from-emerald-500/[0.05] dark:to-transparent" />
              <StudioFinnAvatar active={active} />
              <div className="relative min-w-0 flex-1">
                <div className="flex min-w-0 items-center gap-2">
                  <p className="shrink-0 text-[14px] font-bold text-zinc-950 dark:text-zinc-50" style={DISPLAY}>
                    {title}
                  </p>
                  <span className={cn('inline-flex h-1.5 w-1.5 shrink-0 rounded-full bg-emerald-500', active && 'animate-pulse')} />
                </div>
                <p className="mt-0.5 truncate text-[11.5px] text-zinc-400 dark:text-zinc-500">
                  {active ? 'Acompanhe o raciocínio abaixo' : subtitle}
                </p>
              </div>
              <button
                type="button"
                onClick={onToggleHistory}
                title="Histórico de conversas"
                className={cn(
                  'relative flex h-8 w-8 shrink-0 items-center justify-center rounded-lg transition-colors',
                  historyOpen
                    ? 'bg-zinc-100 text-zinc-700 dark:bg-white/[0.08] dark:text-zinc-100'
                    : 'text-zinc-400 hover:bg-zinc-100 hover:text-zinc-700 dark:hover:bg-white/[0.06] dark:hover:text-zinc-200',
                )}
              >
                <Clock className="h-4 w-4" />
              </button>
              {messages.length > 0 && !active && (
                <button
                  type="button"
                  onClick={onNewChat}
                  title="Nova conversa"
                  className="relative flex h-8 w-8 shrink-0 items-center justify-center rounded-lg text-zinc-400 transition-colors hover:bg-zinc-100 hover:text-zinc-700 dark:hover:bg-white/[0.06] dark:hover:text-zinc-200"
                >
                  <Plus className="h-4 w-4" />
                </button>
              )}
              <button
                type="button"
                onClick={onClose}
                title="Fechar"
                className="relative flex h-8 w-8 shrink-0 items-center justify-center rounded-lg text-zinc-400 transition-colors hover:bg-zinc-100 hover:text-zinc-700 dark:hover:bg-white/[0.06] dark:hover:text-zinc-200"
              >
                <X className="h-4 w-4" />
              </button>
            </div>

            <div
              ref={scrollRef}
              onScroll={handleScroll}
              className="flex-1 space-y-5 overflow-y-auto bg-[linear-gradient(to_bottom,rgba(250,250,250,0.55),rgba(255,255,255,0.92))] px-5 py-5 dark:bg-[linear-gradient(to_bottom,rgba(255,255,255,0.012),rgba(10,10,12,0.0))]"
            >
              {messages.length > 0 ? (
                <div className="space-y-5">
                  {messages.map((message, index) => (
                    <StudioFinnBubble
                      key={message.id}
                      message={message}
                      isLast={index === messages.length - 1}
                      isActive={active}
                      mode={mode}
                      steps={steps}
                      assets={assets}
                      userEmail={userEmail}
                      copied={copiedId === message.id}
                      canAdjust={!disabled}
                      onCopy={handleCopy}
                      onUseAsPrompt={handleUseAsPrompt}
                      onOpenAsset={onOpenAsset}
                      onDeleteAsset={onDeleteAsset}
                      onToggleFavAsset={onToggleFavAsset}
                      onRetryAsset={onRetryAsset}
                      onAdjustAsset={onAdjustAsset}
                    />
                  ))}
                </div>
              ) : (
                <StudioFinnEmptyState onPick={handleQuick} />
              )}

              {(isGeneration || steps.length > 0) && (
                <StudioFinnThinkingPanel steps={steps} mode={mode} active={active} />
              )}

              {/* Live generation panel — the REAL GenerationCard at the chosen
                  aspect ratio, born inside the chat; same actions when done.
                  The same assets keep resolving on the canvas if chat closes. */}
              <AnimatePresence>
                {isGeneration && liveAssets.length > 0 && (
                  <StudioFinnLivePreview
                    assets={liveAssets}
                    onOpen={onOpenAsset}
                    onDelete={onDeleteAsset}
                    onToggleFav={onToggleFavAsset}
                    onRetry={onRetryAsset}
                  />
                )}
              </AnimatePresence>
            </div>
            <div className="border-t border-zinc-100 bg-white/95 p-4 backdrop-blur dark:border-white/[0.07] dark:bg-[#0c0c0e]/95">
              <input
                ref={fileRef}
                type="file"
                accept="image/*"
                multiple
                className="hidden"
                onChange={(e) => { addImages(e.target.files); if (fileRef.current) fileRef.current.value = ''; }}
              />

              <div className="mb-2 flex items-center gap-1 overflow-x-auto px-1">
                {STUDIO_FINN_QUICK_ACTIONS.slice(0, 3).map((item) => (
                  <button
                    key={item}
                    type="button"
                    onClick={() => handleQuick(item)}
                    disabled={disabled}
                    className="inline-flex shrink-0 items-center gap-1 rounded-md px-2 py-1 text-[10.5px] text-zinc-500 transition hover:bg-zinc-100 hover:text-zinc-800 disabled:cursor-not-allowed disabled:opacity-40 dark:text-zinc-400 dark:hover:bg-white/[0.05] dark:hover:text-zinc-200"
                  >
                    <Sparkles className="h-3 w-3" />
                    {item}
                  </button>
                ))}
              </div>

              <div className="rounded-[24px] border border-zinc-200 bg-white shadow-sm transition-all focus-within:border-emerald-400/60 focus-within:ring-[3px] focus-within:ring-emerald-500/15 dark:border-white/[0.09] dark:bg-[#141417] dark:shadow-[0_4px_24px_-8px_rgba(0,0,0,0.5)] dark:focus-within:border-emerald-400/40 dark:focus-within:ring-emerald-500/12">
                {/* attached image thumbnails */}
                {attached.length > 0 && (
                  <div className="flex flex-wrap items-center gap-2 px-3.5 pt-3">
                    {attached.map((img) => (
                      <div key={img.id} className="group/att relative h-12 w-12 overflow-hidden rounded-xl border border-zinc-200 dark:border-white/[0.10]">
                        {/* eslint-disable-next-line @next/next/no-img-element */}
                        <img src={img.url} alt={img.name} className="h-full w-full object-cover" />
                        <button
                          type="button"
                          onClick={() => removeImage(img.id)}
                          className="absolute right-0.5 top-0.5 flex h-4 w-4 items-center justify-center rounded-full bg-black/60 backdrop-blur-sm opacity-0 transition-opacity group-hover/att:opacity-100"
                        >
                          <X className="h-2.5 w-2.5 text-white" />
                        </button>
                      </div>
                    ))}
                  </div>
                )}

                <textarea
                  ref={inputRef}
                  value={input}
                  onChange={(event) => onInputChange(event.target.value)}
                  onKeyDown={(event) => {
                    if (event.key === 'Enter' && !event.shiftKey) {
                      event.preventDefault();
                      if ((input.trim() || attached.length > 0) && !disabled) handleSubmit();
                    }
                  }}
                  disabled={disabled}
                  rows={2}
                  placeholder={disabled ? 'Finn está trabalhando…' : attached.length > 0 ? 'Descreva o que quer com essas imagens…' : 'Pergunte ao Finn Studio ou descreva o criativo…'}
                  className="studio-finn-input w-full resize-none border-0 bg-transparent px-4 pt-3 text-[14px] leading-relaxed text-zinc-900 placeholder-zinc-400 disabled:cursor-not-allowed disabled:opacity-60 dark:text-zinc-100 dark:placeholder-zinc-600"
                />

                <div className="flex items-center justify-between gap-2 px-2.5 pb-2.5 pt-1">
                  <div className="flex items-center gap-1">
                    {/* attach image — Finn can read images to build prompts */}
                    <button
                      type="button"
                      onClick={() => fileRef.current?.click()}
                      disabled={disabled}
                      title="Anexar imagem para o Finn ler"
                      className="flex h-8 w-8 items-center justify-center rounded-lg text-zinc-400 transition-colors hover:bg-zinc-100 hover:text-zinc-700 disabled:cursor-not-allowed disabled:opacity-40 dark:hover:bg-white/[0.06] dark:hover:text-zinc-200"
                    >
                      <Upload className="h-4 w-4" />
                    </button>
                    <span className="hidden items-center gap-1.5 text-[10px] text-zinc-400 sm:flex">
                      <span>Enter envia</span>
                      <span className="h-1 w-1 rounded-full bg-zinc-300 dark:bg-zinc-700" />
                      <span>Shift+Enter quebra linha</span>
                    </span>
                  </div>
                  <button
                    type="button"
                    onClick={handleSubmit}
                    disabled={(!input.trim() && attached.length === 0) || disabled}
                    className={cn(
                      'flex h-9 min-w-9 items-center justify-center rounded-xl px-3 text-[12px] font-semibold transition-all',
                      (input.trim() || attached.length > 0) && !disabled
                        ? 'bg-gradient-to-br from-emerald-500 to-emerald-600 text-white shadow-sm shadow-emerald-500/25 hover:from-emerald-500 hover:to-emerald-500 active:scale-[0.98]'
                        : 'cursor-not-allowed bg-zinc-100 text-zinc-400 dark:bg-white/[0.06]',
                    )}
                  >
                    {disabled ? <RefreshCw className="h-3.5 w-3.5 animate-spin" /> : <ArrowRight className="h-3.5 w-3.5" />}
                  </button>
                </div>
              </div>
            </div>
          </motion.div>
        </div>
      </motion.div>
    </AnimatePresence>
  );
}

function ThemeToggle() {
  const { resolvedTheme, toggleTheme } = useTheme();
  const dark = resolvedTheme === 'dark';
  return (
    <button
      onClick={toggleTheme}
      title={dark ? 'Tema claro' : 'Tema escuro'}
      className="w-8 h-8 inline-flex items-center justify-center rounded-lg border border-zinc-200 dark:border-white/[0.08] text-zinc-600 dark:text-zinc-300 hover:bg-zinc-50 dark:hover:bg-white/[0.04] transition-colors"
    >
      <AnimatePresence mode="wait" initial={false}>
        <motion.span
          key={dark ? 'moon' : 'sun'}
          initial={{ opacity: 0, rotate: -90, scale: 0.6 }}
          animate={{ opacity: 1, rotate: 0, scale: 1 }}
          exit={{ opacity: 0, rotate: 90, scale: 0.6 }}
          transition={{ duration: 0.18 }}
          className="inline-flex"
        >
          {dark ? <Moon className="w-4 h-4" /> : <Sun className="w-4 h-4" />}
        </motion.span>
      </AnimatePresence>
    </button>
  );
}

/* ───────────────────────────────────────────────────────
   Account menu (topbar avatar dropdown)
   ─────────────────────────────────────────────────────── */
function AccountMenu({ email, onShortcuts, onSettings }: { email: string; onShortcuts: () => void; onSettings: () => void }) {
  const [open, setOpen] = useState(false);
  const { theme, setTheme } = useTheme();
  const initial = (email?.[0] || 'U').toUpperCase();

  const items: Array<{ icon: LucideIcon; label: string; fn: () => void }> = [
    { icon: Command, label: 'Atalhos do teclado', fn: onShortcuts },
    { icon: Settings, label: 'Configurações', fn: onSettings },
  ];

  return (
    <div className="relative">
      <button
        onClick={() => setOpen((o) => !o)}
        className="w-8 h-8 rounded-lg bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-[12px] font-bold inline-flex items-center justify-center hover:opacity-90 transition-opacity"
        style={DISPLAY}
        title="Conta"
      >
        {initial}
      </button>
      <AnimatePresence>
        {open && (
          <>
            <div className="fixed inset-0 z-40" onClick={() => setOpen(false)} />
            <motion.div
              initial={{ opacity: 0, y: -6, scale: 0.98 }}
              animate={{ opacity: 1, y: 0, scale: 1 }}
              exit={{ opacity: 0, y: -6, scale: 0.98 }}
              transition={{ duration: 0.14 }}
              className="absolute z-50 top-full mt-2 right-0 w-[244px] rounded-2xl border border-zinc-200 dark:border-white/[0.08] bg-white dark:bg-[#141417] shadow-xl overflow-hidden"
            >
              <div className="px-3.5 py-3 border-b border-zinc-100 dark:border-white/[0.06] flex items-center gap-2.5">
                <span className="w-9 h-9 rounded-lg bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-[14px] font-bold inline-flex items-center justify-center" style={DISPLAY}>{initial}</span>
                <div className="min-w-0">
                  <p className="text-[12.5px] font-semibold text-zinc-900 dark:text-zinc-100 truncate">Conta Business</p>
                  <p className="text-[10.5px] text-zinc-400 truncate">{email || 'usuario@finnextho.com'}</p>
                </div>
              </div>

              {/* theme segmented */}
              <div className="px-3 pt-3 pb-2">
                <p className="text-[9.5px] font-semibold uppercase tracking-wider text-zinc-400 mb-1.5 px-0.5">Tema</p>
                <div className="inline-flex items-center gap-0.5 p-0.5 rounded-lg border border-zinc-200 dark:border-white/[0.08] bg-zinc-50 dark:bg-white/[0.02] w-full">
                  {([['light', 'Claro', Sun], ['dark', 'Escuro', Moon], ['system', 'Auto', Gauge]] as const).map(([v, l, Ico]) => (
                    <button
                      key={v}
                      onClick={() => setTheme(v)}
                      className={cn(
                        'flex-1 h-7 inline-flex items-center justify-center gap-1 rounded-md text-[11px] font-medium transition-colors',
                        theme === v ? 'bg-white dark:bg-white/[0.10] text-zinc-900 dark:text-zinc-100 shadow-sm' : 'text-zinc-400 hover:text-zinc-600 dark:hover:text-zinc-300',
                      )}
                    >
                      <Ico className="w-3 h-3" /> {l}
                    </button>
                  ))}
                </div>
              </div>

              <div className="p-1.5 border-t border-zinc-100 dark:border-white/[0.06]">
                {items.map((it) => (
                  <button
                    key={it.label}
                    onClick={() => { it.fn(); setOpen(false); }}
                    className="w-full flex items-center gap-2.5 px-2.5 py-2 rounded-xl text-left hover:bg-zinc-50 dark:hover:bg-white/[0.04] transition-colors"
                  >
                    <it.icon className="w-4 h-4 text-zinc-500 dark:text-zinc-400" />
                    <span className="text-[12.5px] font-medium text-zinc-700 dark:text-zinc-200">{it.label}</span>
                  </button>
                ))}
                <button
                  onClick={() => { window.location.href = '/business/ads/ai-studio'; }}
                  className="w-full flex items-center gap-2.5 px-2.5 py-2 rounded-xl text-left hover:bg-zinc-50 dark:hover:bg-white/[0.04] transition-colors"
                >
                  <LogOut className="w-4 h-4 text-zinc-500 dark:text-zinc-400" />
                  <span className="text-[12.5px] font-medium text-zinc-700 dark:text-zinc-200">Versão clássica</span>
                </button>
              </div>
            </motion.div>
          </>
        )}
      </AnimatePresence>
    </div>
  );
}

/* ───────────────────────────────────────────────────────
   Keyboard shortcuts modal (?)
   ─────────────────────────────────────────────────────── */
const SHORTCUTS: Array<{ keys: string[]; label: string }> = [
  { keys: ['⌘', 'K'], label: 'Abrir busca / paleta de comandos' },
  { keys: ['⌘', '↵'], label: 'Gerar com o prompt atual' },
  { keys: ['?'], label: 'Mostrar esta ajuda' },
  { keys: ['Esc'], label: 'Fechar diálogos' },
];

function ShortcutsModal({ open, onClose }: { open: boolean; onClose: () => void }) {
  return (
    <AnimatePresence>
      {open && (
        <>
          <motion.div
            initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }}
            className="fixed inset-0 z-[70] bg-black/40 backdrop-blur-sm" onClick={onClose}
          />
          <motion.div
            initial={{ opacity: 0, scale: 0.97, y: 10 }}
            animate={{ opacity: 1, scale: 1, y: 0 }}
            exit={{ opacity: 0, scale: 0.97, y: 10 }}
            transition={{ duration: 0.18 }}
            className="fixed z-[70] inset-0 m-auto h-fit w-[min(460px,92vw)] rounded-2xl border border-zinc-200 dark:border-white/[0.08] bg-white dark:bg-[#141417] shadow-2xl overflow-hidden"
          >
            <div className="px-5 py-4 border-b border-zinc-100 dark:border-white/[0.06] flex items-center justify-between">
              <div className="flex items-center gap-2">
                <Command className="w-4 h-4 text-zinc-400" />
                <h3 className="text-[14px] font-bold text-zinc-900 dark:text-zinc-100" style={DISPLAY}>Atalhos do teclado</h3>
              </div>
              <button onClick={onClose} className="w-8 h-8 rounded-lg hover:bg-zinc-100 dark:hover:bg-white/[0.06] flex items-center justify-center transition-colors">
                <X className="w-4 h-4 text-zinc-500" />
              </button>
            </div>
            <div className="px-5 py-3">
              {SHORTCUTS.map((s) => (
                <div key={s.label} className="flex items-center justify-between py-2.5 border-b border-zinc-100 dark:border-white/[0.05] last:border-0">
                  <span className="text-[12.5px] text-zinc-600 dark:text-zinc-300">{s.label}</span>
                  <div className="flex items-center gap-1">
                    {s.keys.map((k) => (
                      <kbd key={k} className="min-w-[24px] h-6 px-1.5 inline-flex items-center justify-center rounded-md bg-zinc-100 dark:bg-white/[0.06] border border-zinc-200 dark:border-white/[0.08] text-[11px] font-semibold text-zinc-600 dark:text-zinc-300">{k}</kbd>
                    ))}
                  </div>
                </div>
              ))}
            </div>
          </motion.div>
        </>
      )}
    </AnimatePresence>
  );
}

/* ───────────────────────────────────────────────────────
   Command palette (⌘K)
   ─────────────────────────────────────────────────────── */
interface PaletteAction { id: string; label: string; hint: string; icon: LucideIcon; run: () => void; }

function CommandPalette({ open, onClose, actions }: { open: boolean; onClose: () => void; actions: PaletteAction[] }) {
  const [q, setQ] = useState('');
  const [idx, setIdx] = useState(0);

  const filtered = useMemo(
    () => actions.filter((a) => !q.trim() || a.label.toLowerCase().includes(q.toLowerCase()) || a.hint.toLowerCase().includes(q.toLowerCase())),
    [actions, q],
  );

  useEffect(() => { if (open) { setQ(''); setIdx(0); } }, [open]);
  useEffect(() => { setIdx(0); }, [q]);

  const onKey = useCallback((e: React.KeyboardEvent) => {
    if (e.key === 'ArrowDown') { e.preventDefault(); setIdx((i) => Math.min(i + 1, filtered.length - 1)); }
    else if (e.key === 'ArrowUp') { e.preventDefault(); setIdx((i) => Math.max(i - 1, 0)); }
    else if (e.key === 'Enter') { e.preventDefault(); filtered[idx]?.run(); onClose(); }
    else if (e.key === 'Escape') { onClose(); }
  }, [filtered, idx, onClose]);

  return (
    <AnimatePresence>
      {open && (
        <>
          <motion.div
            initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }}
            className="fixed inset-0 z-[60] bg-black/40 backdrop-blur-sm" onClick={onClose}
          />
          <motion.div
            initial={{ opacity: 0, scale: 0.98, y: -8 }}
            animate={{ opacity: 1, scale: 1, y: 0 }}
            exit={{ opacity: 0, scale: 0.98, y: -8 }}
            transition={{ duration: 0.16 }}
            className="fixed z-[60] left-1/2 top-[18vh] -translate-x-1/2 w-[min(560px,92vw)] rounded-2xl border border-zinc-200 dark:border-white/[0.08] bg-white dark:bg-[#141417] shadow-2xl overflow-hidden"
          >
            <div className="flex items-center gap-2.5 px-4 border-b border-zinc-100 dark:border-white/[0.06]">
              <Search className="w-4 h-4 text-zinc-400 flex-shrink-0" />
              <input
                autoFocus
                value={q}
                onChange={(e) => setQ(e.target.value)}
                onKeyDown={onKey}
                placeholder="Buscar ações, páginas, modelos…"
                className="flex-1 h-12 bg-transparent text-[14px] text-zinc-900 dark:text-zinc-100 placeholder-zinc-400 focus:outline-none"
              />
              <kbd className="text-[10px] font-semibold text-zinc-400 bg-zinc-100 dark:bg-white/[0.06] rounded px-1.5 py-0.5">ESC</kbd>
            </div>
            <div className="max-h-[320px] overflow-y-auto p-1.5">
              {filtered.length === 0 && <p className="px-3 py-6 text-center text-[12.5px] text-zinc-400">Nenhuma ação encontrada</p>}
              {filtered.map((a, i) => {
                const Icon = a.icon;
                const active = i === idx;
                return (
                  <button
                    key={a.id}
                    onMouseEnter={() => setIdx(i)}
                    onClick={() => { a.run(); onClose(); }}
                    className={cn('w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-left transition-colors', active ? 'bg-zinc-100 dark:bg-white/[0.07]' : '')}
                  >
                    <span className="w-8 h-8 rounded-lg bg-zinc-100 dark:bg-white/[0.06] flex items-center justify-center flex-shrink-0">
                      <Icon className="w-4 h-4 text-zinc-500 dark:text-zinc-400" />
                    </span>
                    <div className="flex-1 min-w-0">
                      <p className="text-[13px] font-medium text-zinc-900 dark:text-zinc-100 truncate">{a.label}</p>
                      <p className="text-[11px] text-zinc-400 truncate">{a.hint}</p>
                    </div>
                    {active && <ArrowRight className="w-3.5 h-3.5 text-zinc-400 flex-shrink-0" />}
                  </button>
                );
              })}
            </div>
          </motion.div>
        </>
      )}
    </AnimatePresence>
  );
}

/* ───────────────────────────────────────────────────────
   Page
   ─────────────────────────────────────────────────────── */
export default function AiStudioV2() {
  const [section, setSection] = useState<SectionId>('create');
  const [prompt, setPrompt] = useState('');
  const [ratio, setRatio] = useState('1:1');
  const [style, setStyle] = useState('Fotográfico');
  const [brand, setBrand] = useState(true);
  const [count, setCount] = useState(2);
  const [refImages, setRefImages] = useState<RefImage[]>([]);
  const [credits, setCredits] = useState(840);
  const [assets, setAssets] = useState<Asset[]>(SEED_ASSETS);
  const [open, setOpen] = useState<Asset | null>(null);
  const [selectedAssetId, setSelectedAssetId] = useState<string | null>(null);
  const [imageModel, setImageModel] = useState<ModelOption>(MODELS[0]);
  const [videoModel, setVideoModel] = useState<ModelOption>(DEFAULT_VIDEO_MODEL);
  const [demoMode, setDemoMode] = useState(false);
  const [railOpen, setRailOpen] = useState(true);
  const [mobileNav, setMobileNav] = useState(false);
  const [mobileInspector, setMobileInspector] = useState(false);
  const [paletteOpen, setPaletteOpen] = useState(false);
  const [finnOpen, setFinnOpen] = useState(false);
  const [shortcutsOpen, setShortcutsOpen] = useState(false);
  const [composerMode, setComposerMode] = useState<ComposerMode>('finn');
  const [refining, setRefining] = useState(false);
  const [refinedPrompt, setRefinedPrompt] = useState<string | null>(null);
  const [history, setHistory] = useState<string[]>([]);
  const [worklog, setWorklog] = useState<WorklogStep[]>([]);
  const [worklogActive, setWorklogActive] = useState(false);
  const [worklogExpanded, setWorklogExpanded] = useState(true);
  const [finnMessages, setFinnMessages] = useState<ChatMsg[]>(() => readStudioFinnHistory());
  const [finnStreamMode, setFinnStreamMode] = useState<StudioFinnStreamMode>('chat');
  const [liveAssetIds, setLiveAssetIds] = useState<string[]>([]);
  const [finnConversations, setFinnConversations] = useState<StudioFinnConversation[]>(() => readStudioFinnConversations());
  const [finnConversationId, setFinnConversationId] = useState<string | null>(null);
  const [finnHistoryOpen, setFinnHistoryOpen] = useState(false);
  const demoNotified = useRef(false);
  const finnStreamRef = useRef<EventSource | null>(null);
  const assetsRef = useRef<Asset[]>(SEED_ASSETS);
  const liveAssetIdsRef = useRef<string[]>([]);

  // Inject Studio Finn styles on mount so the input-focus override (kills the
  // global blue .chat-input ring) applies to the composer even before the chat opens.
  useEffect(() => { injectStudioFinnStyles(); }, []);

  useEffect(() => () => {
    finnStreamRef.current?.close();
    finnStreamRef.current = null;
  }, []);

  useEffect(() => {
    assetsRef.current = assets;
  }, [assets]);

  useEffect(() => {
    try {
      const clean = serializeStudioFinnMessages(finnMessages);
      if (clean.length) localStorage.setItem(STUDIO_FINN_HISTORY_KEY, JSON.stringify(clean));
      else localStorage.removeItem(STUDIO_FINN_HISTORY_KEY);
    } catch {
      /* ignore local persistence errors */
    }
  }, [finnMessages]);

  // Upsert the live conversation into the saved history list (debounced via the
  // settle of streaming). Creates an id on first content; updates title+messages.
  useEffect(() => {
    const clean = serializeStudioFinnMessages(finnMessages);
    if (clean.length === 0) return;
    // wait until streaming settles so we store finished turns
    if (finnMessages.some((m) => m.streaming)) return;
    setFinnConversations((prev) => {
      const id = finnConversationId || `conv-${Date.now()}`;
      if (!finnConversationId) {
        // assign id in a microtask to avoid setState-in-render warnings
        Promise.resolve().then(() => setFinnConversationId(id));
      }
      const entry: StudioFinnConversation = {
        id,
        title: deriveStudioFinnTitle(clean),
        messages: clean,
        updatedAt: Date.now(),
      };
      const next = [entry, ...prev.filter((c) => c.id !== id)].slice(0, STUDIO_FINN_CONVERSATIONS_LIMIT);
      writeStudioFinnConversations(next);
      return next;
    });
  }, [finnMessages, finnConversationId]);

  // Prompt history (persisted locally).
  useEffect(() => {
    try {
      const raw = localStorage.getItem('studio-v2-prompt-history');
      if (raw) setHistory(JSON.parse(raw));
    } catch { /* ignore */ }
  }, []);
  const pushHistory = useCallback((p: string) => {
    setHistory((prev) => {
      const next = [p, ...prev.filter((x) => x !== p)].slice(0, 8);
      try { localStorage.setItem('studio-v2-prompt-history', JSON.stringify(next)); } catch { /* ignore */ }
      return next;
    });
  }, []);
  const clearHistory = useCallback(() => {
    setHistory([]);
    try { localStorage.removeItem('studio-v2-prompt-history'); } catch { /* ignore */ }
  }, []);

  // Reference image upload (frontend object URLs; backend wires real upload).
  const addRefs = useCallback((files: FileList | null) => {
    if (!files || files.length === 0) return;
    const imgs = Array.from(files).filter((f) => f.type.startsWith('image/'));
    if (imgs.length === 0) { toast.error('Selecione arquivos de imagem'); return; }
    const next = imgs.map((f) => ({
      id: `ref-${Date.now()}-${Math.random().toString(36).slice(2, 7)}`,
      url: URL.createObjectURL(f),
      name: f.name,
      file: f,
      mimeType: f.type,
    }));
    setRefImages((prev) => [...prev, ...next].slice(0, 6));
    toast.success(`${next.length} ${next.length === 1 ? 'referência adicionada' : 'referências adicionadas'}`);
  }, []);
  const removeRef = useCallback((id: string) => {
    setRefImages((prev) => {
      const target = prev.find((r) => r.id === id);
      if (target) URL.revokeObjectURL(target.url);
      return prev.filter((r) => r.id !== id);
    });
  }, []);

  const handleToggleFav = useCallback(async (id: string) => {
    const target = assetsRef.current.find((asset) => asset.id === id);
    if (!target || target.state !== 'done') return;

    const nextFav = !target.fav;
    const nextTags = Array.from(new Set([...(target.tags || []), ...(nextFav ? [STUDIO_FAVORITE_TAG] : [])]))
      .filter((tag) => nextFav || tag !== STUDIO_FAVORITE_TAG);

    const applyFavorite = (fav: boolean, tags: string[]) => {
      setAssets((prev) => {
        const next = prev.map((asset) => (
          isSameStudioAsset(asset, target) ? { ...asset, fav, tags } : asset
        ));
        assetsRef.current = next;
        return next;
      });
      setOpen((cur) => (cur && isSameStudioAsset(cur, target) ? { ...cur, fav, tags } : cur));
    };

    applyFavorite(nextFav, nextTags);

    if (!target.persistedId) {
      toast(nextFav ? 'Favorito local marcado' : 'Favorito local removido', { icon: nextFav ? '★' : '☆' });
      return;
    }

    try {
      await growthAPI.updateCreative(target.persistedId, { tags: nextTags });
      toast.success(nextFav ? 'Favorito salvo' : 'Favorito removido');
    } catch (error) {
      console.warn('[AI Studio] Failed to persist favorite state', error);
      applyFavorite(Boolean(target.fav), target.tags || []);
      toast.error('Nao consegui salvar o favorito. Tente novamente.');
    }
  }, []);

  const handleOpenAsset = useCallback((asset: Asset) => {
    setSelectedAssetId(asset.id);
    setOpen(asset);
  }, []);


  const userEmail = useMemo(() => {
    if (typeof window === 'undefined') return '';
    try { return localStorage.getItem('userEmail') || localStorage.getItem('email') || ''; }
    catch { return ''; }
  }, []);

  // Worklog helpers: push a step, patch a step, and stream text into its detail.
  const pushStep = useCallback((step: WorklogStep) => setWorklog((prev) => [...prev, step]), []);
  const patchStep = useCallback((id: string, patch: Partial<WorklogStep>) =>
    setWorklog((prev) => prev.map((s) => (s.id === id ? { ...s, ...patch } : s))), []);
  const streamInto = useCallback((id: string, text: string, speedMs = 14) =>
    new Promise<void>((resolve) => {
      let i = 0;
      const chunkSize = text.length > 420 ? 7 : text.length > 180 ? 5 : 3;
      const tick = () => {
        i = Math.min(i + chunkSize, text.length);
        setWorklog((prev) => prev.map((s) => (s.id === id ? { ...s, detail: text.slice(0, i) } : s)));
        if (i < text.length) setTimeout(tick, speedMs);
        else resolve();
      };
      tick();
    }), []);

  const kind: AssetKind = section === 'video' ? 'video' : 'image';
  const activeModel = kind === 'video' ? videoModel : imageModel;
  const setActiveModel = useCallback((m: ModelOption) => {
    if (m.kind === 'video') setVideoModel(m); else setImageModel(m);
  }, []);

  // Load the real FNC wallet balance on mount.
  useEffect(() => {
    let alive = true;
    (async () => {
      if (!hasActiveCompany()) { setDemoMode(true); return; }
      try {
        const eco = await aiStudioAPI.getCreditEconomy();
        if (alive && eco?.studioWallet?.balance != null) {
          setCredits(Math.round(eco.studioWallet.balance));
        }
      } catch {
        // Wallet/readiness failures must not turn the whole Studio into a
        // simulated product. Keep the default balance visible and let each
        // production action fail or pass against its real backend contract.
      }
    })();
    return () => { alive = false; };
  }, []);

  useEffect(() => {
    let alive = true;
    if (!hasActiveCompany()) return () => { alive = false; };

    growthAPI.listCreatives({ limit: 50, includeArchived: false })
      .then((result) => {
        if (!alive) return;
        const persisted = result.assets
          .map((asset, index) => persistedCreativeToStudioAsset(asset, index))
          .filter((asset): asset is Asset => Boolean(asset));

        if (!persisted.length) return;

        setAssets((prev) => {
          const existingPersisted = new Set(
            prev.map((asset) => asset.persistedId).filter((value): value is string => Boolean(value)),
          );
          const existingUrls = new Set(
            prev.map((asset) => asset.url).filter((value): value is string => Boolean(value)),
          );
          const incoming = persisted.filter((asset) => {
            if (asset.persistedId && existingPersisted.has(asset.persistedId)) return false;
            if (asset.url && existingUrls.has(asset.url)) return false;
            return true;
          });
          const next = incoming.length ? [...incoming, ...prev] : prev;
          assetsRef.current = next;
          return next;
        });
      })
      .catch((error) => {
        console.warn('[AI Studio] Failed to load persisted creatives', error);
      });

    return () => { alive = false; };
  }, []);

  const notifyDemoOnce = useCallback(() => {
    if (demoNotified.current) return;
    demoNotified.current = true;
    toast('Modo demonstração — geração simulada', { icon: '✨', duration: 4000 });
  }, []);

  // Resolve one asset: real generation when possible, demo placeholder otherwise.
  const resolveAsset = useCallback(async (
    id: string,
    p: string,
    r: string,
    k: AssetKind,
    sourceAsset?: Asset | null,
    publicPrompt = p,
    referenceImages?: StudioReferenceImages,
  ) => {
    const startedAt = Date.now();
    const displayPrompt = cleanStudioPublicPrompt(publicPrompt) || cleanStudioPublicPrompt(p) || p;
    const markDone = (patch: Partial<Asset>) =>
      setAssets((prev) => {
        const next = prev.map((a) => a.id === id ? { ...a, state: 'done' as const, progress: 100, ...patch } : a);
        assetsRef.current = next;
        return next;
      });
    const markFailed = (msg: string) =>
      setAssets((prev) => {
        const next = prev.map((a) => a.id === id ? { ...a, state: 'failed' as const, error: msg } : a);
        assetsRef.current = next;
        return next;
      });

    // Demo mode: simulated success with placeholder tile.
    if (demoMode || !hasActiveCompany()) {
      notifyDemoOnce();
      await new Promise((res) => setTimeout(res, 1400 + Math.random() * 1200));
      markDone({});
      return true;
    }

    if (k === 'image') {
      let res = sourceAsset?.url
        ? await improveImageReal(sourceAsset.url, p, r, activeModel, referenceImages)
        : await generateImageReal(p, r, activeModel, referenceImages);
      if (sourceAsset?.url && res.error === 'network') {
        res = await generateImageReal(p, r, activeModel, referenceImages);
      }
      if (res.ok && res.url) {
        const persistedId = await persistGeneratedCreative({
          kind: 'image',
          prompt: displayPrompt,
          ratio: r,
          url: res.url,
          model: activeModel,
          durationMs: Date.now() - startedAt,
        });
        markDone({
          url: res.url,
          persistedId,
          sourceAssetId: sourceAsset?.id,
          sourcePersistedId: sourceAsset?.persistedId,
        });
        return true;
      }
      // Real backend failures stay failed; demo is only used by explicit demo/no-company mode.
      if (res.error === 'network') {
        markFailed('Falha de rede ao gerar imagem. Nada foi salvo.');
        return false;
      }
      markFailed(res.error || 'Falha na geração');
      return false;
    }

    // video: kick off + poll
    const videoPrompt = buildStudioVideoPrompt(p, Boolean(referenceImages?.length));
    const res = await generateVideoReal(videoPrompt, r, activeModel, referenceImages);
    if (!res.ok || !res.jobId) {
      if (res.error === 'network') {
        markFailed('Falha de rede ao iniciar video. Nada foi salvo.');
        return false;
      }
      markFailed(res.error || 'Falha na geração');
      return false;
    }
    setAssets((prev) => {
      const next = prev.map((a) => a.id === id ? { ...a, jobId: res.jobId } : a);
      assetsRef.current = next;
      return next;
    });
    const final = await pollVideo(res.jobId);
    if (final.ok && final.url) {
      const persistedId = await persistGeneratedCreative({
        kind: 'video',
        prompt: displayPrompt,
        ratio: r,
        url: final.url,
        model: activeModel,
        durationMs: Date.now() - startedAt,
      });
      markDone({ url: final.url, persistedId });
      return true;
    }
    markFailed(final.error || 'Falha ao processar vídeo');
    return false;
  }, [activeModel, demoMode, notifyDemoOnce]);

  // Pure generation: fan out a batch of N assets for a finalized prompt.
  // Resolves with the number of successful generations.
  const runBatch = useCallback((
    p: string,
    r: string,
    k: AssetKind,
    sourceAsset?: Asset | null,
    publicPrompt = p,
    referenceImages?: StudioReferenceImages,
    options?: { count?: number; costPerAsset?: number },
  ): Promise<number> => {
    const n = options?.count || count;
    const costPerAsset = Math.max(0, Math.round(options?.costPerAsset ?? activeModel.cost));
    const displayPrompt = cleanStudioPublicPrompt(publicPrompt) || cleanStudioPublicPrompt(p) || p;
    const batch: Asset[] = Array.from({ length: n }).map((_, i) => ({
      id: `g-${Date.now()}-${i}`,
      kind: k,
      state: 'generating' as AssetState,
      prompt: displayPrompt,
      model: activeModel.name,
      ratio: r,
      tone: Math.random(),
      progress: 12 + Math.random() * 25,
      cost: costPerAsset,
      sourceAssetId: sourceAsset?.id,
      sourcePersistedId: sourceAsset?.persistedId,
    }));

    // Track this batch's ids so the Finn chat can mirror the live generation.
    const batchIds = batch.map((b) => b.id);
    liveAssetIdsRef.current = batchIds;
    setLiveAssetIds(batchIds);
    setAssets((prev) => {
      const next = [...batch, ...prev];
      assetsRef.current = next;
      return next;
    });

    const label = k === 'video' ? 'vídeo' : 'imagem';
    const toastId = toast.loading(`Gerando ${n > 1 ? `${n} ${label}s` : `1 ${label}`}…`);

    return Promise.allSettled(batch.map((b) => resolveAsset(b.id, p, r, k, sourceAsset, displayPrompt, referenceImages))).then((results) => {
      const okCount = results.filter((x) => x.status === 'fulfilled' && x.value).length;
      if (okCount === 0) {
        toast.error('Nenhuma geração concluída', { id: toastId });
      } else if (okCount < n) {
        toast.success(`${okCount}/${n} prontas`, { id: toastId });
      } else {
        toast.success(n > 1 ? `${n} ${label}s prontas!` : 'Geração concluída!', { id: toastId });
      }
      // refresh real balance after a real generation
      if (!demoMode && hasActiveCompany()) {
        aiStudioAPI.getCreditEconomy()
          .then((eco) => { if (eco?.studioWallet?.balance != null) setCredits(Math.round(eco.studioWallet.balance)); })
          .catch(() => {});
      } else {
        setCredits((c) => Math.max(0, c - activeModel.cost * n));
      }
      return okCount;
    });
  }, [count, activeModel, resolveAsset, demoMode]);

  const patchFinnMessage = useCallback((id: string, patch: Partial<ChatMsg>) => {
    setFinnMessages((prev) => prev.map((message) => (message.id === id ? { ...message, ...patch } : message)));
  }, []);

  const startNewStudioFinnConversation = useCallback(() => {
    finnStreamRef.current?.close();
    finnStreamRef.current = null;
    setFinnMessages([]);
    setWorklog([]);
    setWorklogActive(false);
    setRefining(false);
    setRefinedPrompt(null);
    setFinnStreamMode('chat');
    liveAssetIdsRef.current = [];
    setLiveAssetIds([]);
    setFinnConversationId(null); // next message opens a fresh saved conversation
    setFinnHistoryOpen(false);
    setPrompt('');
    try { localStorage.removeItem(STUDIO_FINN_HISTORY_KEY); } catch { /* ignore */ }
  }, []);

  const loadStudioFinnConversation = useCallback((id: string) => {
    const conv = finnConversations.find((c) => c.id === id);
    if (!conv) return;
    finnStreamRef.current?.close();
    finnStreamRef.current = null;
    setFinnMessages(conv.messages);
    setFinnConversationId(conv.id);
    setWorklog([]);
    setWorklogActive(false);
    setRefining(false);
    setRefinedPrompt(null);
    setFinnStreamMode('chat');
    liveAssetIdsRef.current = [];
    setLiveAssetIds([]);
    setFinnHistoryOpen(false);
  }, [finnConversations]);

  const deleteStudioFinnConversation = useCallback((id: string) => {
    setFinnConversations((prev) => {
      const next = prev.filter((c) => c.id !== id);
      writeStudioFinnConversations(next);
      return next;
    });
    // if deleting the open one, clear the canvas chat too
    setFinnConversationId((cur) => {
      if (cur === id) {
        setFinnMessages([]);
        try { localStorage.removeItem(STUDIO_FINN_HISTORY_KEY); } catch { /* ignore */ }
        return null;
      }
      return cur;
    });
  }, []);

  const sendStudioFinnChat = useCallback((raw: string) => {
    const text = raw.trim();
    if (!text || worklogActive) return;

    finnStreamRef.current?.close();
    finnStreamRef.current = null;

    const now = Date.now();
    const userMessage: ChatMsg = { id: `studio-user-${now}`, role: 'user', content: text, createdAt: now };
    const assistantId = `studio-finn-${now}`;
    const assistantMessage: ChatMsg = { id: assistantId, role: 'assistant', content: '', streaming: true, createdAt: now };
    const canvasContext = buildStudioCanvasContext(assets, refinedPrompt, selectedAssetId);
    const historyMessages = finnMessages
      .filter((message) => !message.streaming && message.content)
      .slice(-10)
      .map((message) => {
        const refs = describeStudioFinnAssetRefs(message.assetRefs);
        return {
          role: message.role,
          content: refs ? `${message.content}\n\nCriativos vinculados no Studio:\n${refs}` : message.content,
        };
      });

    pushHistory(text);
    setPrompt('');
    setFinnOpen(true);
    setFinnStreamMode('chat');
    setWorklog([]);
    setWorklogExpanded(true);
    setWorklogActive(true);
    setRefining(true);
    setFinnMessages((prev) => [...prev, userMessage, assistantMessage]);

    const finish = (content?: string) => {
      if (content) patchFinnMessage(assistantId, { content, streaming: false });
      else patchFinnMessage(assistantId, { streaming: false });
      setWorklogActive(false);
      setRefining(false);
    };

    if (demoMode || !hasActiveCompany()) {
      const demoText = FINN_DEMO_RESPONSES[0];
      let index = 0;
      const tick = () => {
        index = Math.min(index + 4, demoText.length);
        patchFinnMessage(assistantId, { content: demoText.slice(0, index), streaming: index < demoText.length });
        if (index < demoText.length) window.setTimeout(tick, 16);
        else finish();
      };
      window.setTimeout(tick, 360);
      return;
    }

    aiStudioAPI.openBrainStream({
      message: text,
      goal: 'conversion',
      format: ratioToFormat(ratio),
      output: kind,
      briefing: buildStudioFinnChatPrompt(text, kind, ratio, activeModel.name, canvasContext),
      history: historyMessages,
      currentRoute: '/business/ads/ai-studio-v2',
    }).then((eventSource) => {
      finnStreamRef.current = eventSource;
      let buffer = '';
      let closed = false;

      const close = (fallback?: string) => {
        if (closed) return;
        closed = true;
        eventSource.close();
        finnStreamRef.current = null;
        const visibleText = decodeStudioFinnStreamBuffer(buffer);
        finish(visibleText || fallback || 'Não consegui responder agora. Tente novamente em alguns segundos.');
      };

      eventSource.addEventListener('chunk', (event) => {
        try {
          const data = JSON.parse((event as MessageEvent).data || '{}') as { chunk?: unknown; delta?: unknown; message?: unknown };
          const chunk = typeof data.chunk === 'string'
            ? data.chunk
            : typeof data.delta === 'string'
              ? data.delta
              : typeof data.message === 'string'
                ? data.message
                : '';
          if (!chunk) return;
          buffer += chunk;
          patchFinnMessage(assistantId, { content: decodeStudioFinnStreamBuffer(buffer), streaming: true });
        } catch {
          /* ignore malformed stream chunks */
        }
      });

      eventSource.addEventListener('complete', (event) => {
        try {
          const data = JSON.parse((event as MessageEvent).data || '{}') as { ok?: boolean; error?: string };
          close(data.ok === false ? data.error || 'brain_stream_failed' : undefined);
        } catch {
          close();
        }
      });

      eventSource.onerror = () => {
        close();
      };
    }).catch(() => {
      finish('Erro ao chamar o Finn Studio. Verifique a conexão e tente novamente.');
    });
  }, [activeModel.name, assets, demoMode, finnMessages, kind, patchFinnMessage, pushHistory, ratio, refinedPrompt, selectedAssetId, worklogActive]);

  // Entry point. Drives the live worklog (thinking trace): in Finn mode the
  // raw input is interpreted → rewritten into an assertive prompt → and THAT
  // refined prompt is what reaches the API. Every step streams in-place so the
  // user sees the reasoning before credits are spent (no wasted retries).
  const handleGenerate = useCallback(async (opts?: {
    prompt?: string;
    sourceAsset?: Asset | null;
    forceGenerate?: boolean;
    referenceImages?: StudioReferenceImages;
  }) => {
    const overridePrompt = opts?.prompt?.trim();
    const raw = overridePrompt || prompt.trim();
    if (!raw || refining || worklogActive) return;
    const r = ratio;
    const k = kind;
    let referenceImages = opts?.referenceImages;
    if (!referenceImages && refImages.length > 0) {
      try {
        referenceImages = await buildStudioReferenceImages(refImages);
      } catch {
        toast.error('Nao consegui ler as referencias anexadas');
        return;
      }
    }
    const isFinnRun = composerMode === 'finn';
    // Direct adjustment buttons force generation (skip the "is this a chat?" check).
    const shouldGenerateWithFinn = !isFinnRun || opts?.forceGenerate || isStudioGenerationIntent(raw, k);
    const sourceAsset = opts?.sourceAsset !== undefined
      ? opts.sourceAsset
      : (isFinnRun && k === 'image' && isStudioImageEditIntent(raw)
        ? getStudioSourceAsset(assetsRef.current, selectedAssetId)
        : null);
    const baseGenerationSourcePrompt = isFinnRun
      ? resolveStudioGenerationSourcePrompt(raw, k, refinedPrompt, finnMessages, sourceAsset)
      : raw;
    const referenceNote = k === 'image'
      ? buildReferencePreservationNote(referenceImages?.length || 0)
      : '';
    const generationSourcePrompt = referenceNote
      ? `${baseGenerationSourcePrompt}\n\n${referenceNote}`
      : baseGenerationSourcePrompt;
    const publicPrompt = cleanStudioPublicPrompt(raw) || raw;
    const generationCount = isFinnRun
      ? resolveFinnRequestedCount(raw, count)
      : count;

    if (isFinnRun && !shouldGenerateWithFinn) {
      sendStudioFinnChat(raw);
      return;
    }

    if (k === 'video' && !referenceImages?.length && selectedAssetId) {
      const selectedVideoSource = getStudioSourceAsset(assetsRef.current, selectedAssetId);
      if (selectedVideoSource?.url) {
        try {
          referenceImages = await buildStudioReferenceImages([{
            id: `video-source-${selectedVideoSource.id}`,
            url: selectedVideoSource.url,
            name: selectedVideoSource.prompt || 'produto-selecionado',
          }]);
        } catch {
          toast.error('Nao consegui ler a imagem selecionada para guiar o video');
          return;
        }
      }
    }

    if (k === 'video' && !referenceImages?.length && shouldRequireVideoReference(raw)) {
      const message = buildVideoReferenceRequiredMessage();
      toast.error('Anexe ou selecione uma imagem antes de gerar video de produto.');
      setFinnOpen(true);
      setFinnMessages((prev) => [
        ...prev,
        { id: `studio-user-video-gate-${Date.now()}`, role: 'user', content: raw, createdAt: Date.now() },
        { id: `studio-assistant-video-gate-${Date.now()}`, role: 'assistant', content: message, createdAt: Date.now() },
      ]);
      return;
    }

    let costPreview: StudioGenerationCostPreview | null = null;
    let balanceBefore = credits;
    const fallbackCost = activeModel.cost * generationCount;
    if (!demoMode && hasActiveCompany()) {
      try {
        const [preview, economy] = await Promise.all([
          getStudioGenerationCostPreview(k, r, activeModel, generationCount),
          aiStudioAPI.getCreditEconomy().catch(() => null),
        ]);
        costPreview = preview;
        if (economy?.studioWallet?.balance != null) {
          balanceBefore = Math.round(economy.studioWallet.balance);
          setCredits(balanceBefore);
        }
      } catch (error) {
        console.warn('[AI Studio] Failed to quote generation cost', error);
        toast.error('Nao consegui cotar o custo do Studio. Geracao bloqueada para evitar cobranca invisivel.');
        return;
      }

      if (!costPreview) {
        toast.error('Nao consegui cotar o custo do Studio. Geracao bloqueada para evitar cobranca invisivel.');
        return;
      }
      if (costPreview.blocked) {
        toast.error(`Geracao bloqueada pelo provedor: ${costPreview.blockReason || 'configuracao indisponivel'}`);
        return;
      }
      if (costPreview.allowed === false) {
        toast.error(costPreview.upgradeMessage || `Limite insuficiente para gerar: custo estimado ${costPreview.credits.toLocaleString('pt-BR')} FNC.`);
        setSection('credits');
        return;
      }
    }
    const generationCost = Math.max(0, Math.round(costPreview?.credits ?? fallbackCost));
    const costPerAsset = Math.max(0, Math.ceil(generationCost / Math.max(1, generationCount)));

    const generationAssistantId = `studio-finn-generation-${Date.now()}`;

    pushHistory(raw);
    setWorklog([]);
    setWorklogExpanded(true);
    setWorklogActive(true);
    liveAssetIdsRef.current = [];
    setLiveAssetIds([]);
    setFinnOpen(isFinnRun);
    setFinnStreamMode('generation');
    if (isFinnRun) {
      setFinnMessages((prev) => [
        ...prev,
        { id: `studio-user-generation-${Date.now()}`, role: 'user', content: raw, createdAt: Date.now() },
        { id: generationAssistantId, role: 'assistant', content: 'Vou estruturar esse pedido e gerar no canvas do Studio. Acompanhe o raciocínio e o preview ao vivo abaixo.', streaming: false, createdAt: Date.now() },
      ]);
    }

    let finalPrompt = generationSourcePrompt;

    if (isFinnRun) {
      setRefining(true);

      // 1 · interpret intent
      pushStep({ id: 'interpret', label: 'Interpretando seu pedido', icon: Search, status: 'active' });
      await streamInto('interpret', buildInterpretation(sourceAsset ? publicPrompt : generationSourcePrompt, k));
      patchStep('interpret', { status: 'done' });

      // 2 · optimize prompt (real improvePrompt API + local fallback)
      pushStep({ id: 'optimize', label: 'Otimizando o prompt', icon: Wand2, status: 'active' });
      const result = await refinePromptWithFinn(generationSourcePrompt, k, demoMode, style);
      finalPrompt = result.prompt;
      const visibleOptimizedPrompt = cleanStudioPublicPrompt(result.prompt) || publicPrompt;
      await streamInto('optimize', visibleOptimizedPrompt);
      patchStep('optimize', { status: 'done' });
      setRefinedPrompt(visibleOptimizedPrompt);
      setRefining(false);
    }

    pushStep({ id: 'billing', label: 'Conferindo creditos', icon: CircleDollarSign, status: 'active' });
    await streamInto(
      'billing',
      demoMode || !hasActiveCompany()
        ? `Modo demonstracao · custo visual ${generationCost.toLocaleString('pt-BR')} FNC`
        : buildStudioBillingDetail(generationCost, balanceBefore, costPreview),
      8,
    );
    patchStep('billing', { status: 'done' });

    // 3 · dispatch to the selected model
    pushStep({ id: 'dispatch', label: `Enviando para ${activeModel.name}`, icon: Zap, status: 'active' });
    await streamInto('dispatch', `Modelo ${activeModel.name} · ${generationCount} ${generationCount > 1 ? 'variações' : 'variação'} · ${r} · ${generationCost.toLocaleString('pt-BR')} FNC`, 10);
    patchStep('dispatch', { status: 'done' });

    // 4 · render — keep the worklog visible and stable while cards appear.
    pushStep({ id: 'render', label: `Gerando ${k === 'video' ? 'vídeo' : 'imagem'}`, icon: k === 'video' ? Video : ImageIcon, status: 'active' });
    setPrompt('');
    const ok = await runBatch(finalPrompt, r, k, sourceAsset, publicPrompt, referenceImages, { count: generationCount, costPerAsset });
    const generatedRefs = liveAssetIdsRef.current.length > 0
      ? liveAssetIdsRef.current
          .map((id) => assetsRef.current.find((asset) => asset.id === id))
          .filter((asset): asset is Asset => Boolean(asset))
          .map(assetToStudioFinnRef)
      : [];
    patchStep('render', {
      status: ok > 0 ? 'done' : 'error',
      detail: ok > 0 ? `${ok} ${ok > 1 ? 'criativos prontos' : 'criativo pronto'} na biblioteca` : 'Nenhuma geração concluída — tente refinar o pedido',
    });

    setWorklogActive(false);
    if (isFinnRun) {
      patchFinnMessage(generationAssistantId, {
        content: ok > 0
          ? `${ok > 1 ? `Prontos! Gerei ${ok} criativos` : 'Pronto! Gerei seu criativo'} — também salvos na biblioteca. Quer ajustar algo ou ficou bom assim?`
          : 'Não consegui concluir a geração agora. Ajuste o pedido ou tente novamente.',
        streaming: false,
        assetRefs: generatedRefs.length ? generatedRefs : undefined,
      });
      // The persisted card now lives in the message — drop the live preview to
      // avoid showing the same creative twice.
      if (generatedRefs.length) {
        liveAssetIdsRef.current = [];
        setLiveAssetIds([]);
      }
      return;
    }

    setTimeout(() => {
      setWorklog([]);
      setFinnOpen(false);
    }, 3000);
  }, [prompt, refining, worklogActive, ratio, kind, refImages, composerMode, selectedAssetId, refinedPrompt, finnMessages, sendStudioFinnChat, demoMode, style, runBatch, activeModel, count, pushStep, patchStep, streamInto, pushHistory, patchFinnMessage]);

  // Direct adjustment from a card button (Ajustar / Remover fundo / Variar).
  // Selects the asset as the edit base and runs an image-edit generation.
  const handleAdjustAsset = useCallback((asset: Asset, instruction: string) => {
    if (refining || worklogActive) return;
    if (asset.kind !== 'image' || asset.state !== 'done' || !asset.url) {
      toast.error('Só consigo ajustar uma imagem pronta');
      return;
    }
    setComposerMode('finn');
    setSelectedAssetId(asset.id);
    setFinnOpen(true);
    void handleGenerate({ prompt: instruction, sourceAsset: asset, forceGenerate: true });
  }, [refining, worklogActive, handleGenerate]);

  const handleRemix = useCallback((p: string) => {
    setPrompt(p);
    setSection('create');
  }, []);

  const handleRetryAsset = useCallback((asset: Asset) => {
    if (!asset?.id) return;
    setAssets((prev) => {
      const next = prev.map((item) => (
        item.id === asset.id ? { ...item, state: 'generating' as const, progress: 10, error: undefined } : item
      ));
      assetsRef.current = next;
      return next;
    });
    void resolveAsset(asset.id, asset.prompt, asset.ratio, asset.kind);
  }, [resolveAsset]);

  const handleDelete = useCallback(async (id: string) => {
    const target = assetsRef.current.find((asset) => asset.id === id);
    if (!target) return;

    const toastId = `studio-delete-${target.persistedId || target.id}`;
    if (target.persistedId) {
      toast.loading('Arquivando criativo da galeria...', { id: toastId });
      try {
        await growthAPI.archiveCreative(target.persistedId);
      } catch (error) {
        console.warn('[AI Studio] Failed to archive persisted creative', error);
        toast.error('Nao consegui arquivar no backend. Nada foi removido.', { id: toastId });
        return;
      }
    }

    setSelectedAssetId((current) => (current === target.id ? null : current));
    setOpen((cur) => (cur && isSameStudioAsset(cur, target) ? null : cur));
    setAssets((prev) => {
      const next = prev.filter((asset) => !isSameStudioAsset(asset, target));
      assetsRef.current = next;
      return next;
    });
    setFinnMessages((prev) => stripAssetRefsFromMessages(prev, target));
    setFinnConversations((prev) => {
      const next = prev.map((conversation) => ({
        ...conversation,
        messages: stripAssetRefsFromMessages(conversation.messages, target),
      }));
      writeStudioFinnConversations(next);
      return next;
    });
    liveAssetIdsRef.current = liveAssetIdsRef.current.filter((assetId) => assetId !== target.id);
    setLiveAssetIds((prev) => prev.filter((assetId) => assetId !== target.id));
    toast.success('Criativo removido da biblioteca', { id: toastId, icon: '🗑' });
  }, []);

  const handleRecharge = useCallback(async (pack: RechargePackage) => {
    if (!demoMode) {
      if (!pack.priceId || !pack.enabled) {
        toast.error('Pacote de creditos Studio sem priceId Stripe configurado.');
        return;
      }
      const session = await businessSubscriptionAPI.createCreditsCheckoutSession(
        pack.priceId,
        pack.fnc,
        pack.creditType || 'studio_credits',
      );
      if (!session?.url) {
        toast.error('Checkout Stripe nao retornou URL.');
        return;
      }
      window.location.assign(session.url);
      return;
    }
    setCredits((c) => c + pack.fnc);
    toast.success(`+${pack.fnc.toLocaleString('pt-BR')} FNC adicionados`);
  }, [demoMode]);

  const _handleApplyFinnPrompt = useCallback((text: string) => {
    // Extract first ** block as prompt, else use first line (max 220 chars).
    const boldMatch = text.match(/\*\*(.+?)\*\*/);
    const candidate = boldMatch ? boldMatch[1] : text.split('\n')[0];
    setPrompt(candidate.slice(0, 220).trim());
    setSection('create');
  }, []);

  const handleUseTemplate = useCallback((t: typeof TEMPLATES[number]) => {
    setPrompt(t.prompt);
    setRatio(t.ratio);
    setSection(t.kind === 'video' ? 'video' : 'create');
    toast.success(`Template "${t.title}" carregado`);
  }, []);

  // Global keyboard shortcuts: ⌘K palette · ? help
  useEffect(() => {
    const isTyping = () => {
      const el = document.activeElement as HTMLElement | null;
      return !!el && (el.tagName === 'INPUT' || el.tagName === 'TEXTAREA' || el.isContentEditable);
    };
    const onKey = (e: KeyboardEvent) => {
      if ((e.metaKey || e.ctrlKey) && e.key.toLowerCase() === 'k') {
        e.preventDefault();
        setPaletteOpen((o) => !o);
      } else if (e.key === '?' && !isTyping()) {
        e.preventDefault();
        setShortcutsOpen((o) => !o);
      } else if (e.key === 'Escape') {
        // Close any open dialog/overlay (palette handles its own Esc internally).
        setShortcutsOpen(false);
        setOpen(null);
        setMobileInspector(false);
        setMobileNav(false);
      }
    };
    window.addEventListener('keydown', onKey);
    return () => window.removeEventListener('keydown', onKey);
  }, []);

  const paletteActions: PaletteAction[] = useMemo(() => [
    ...ALL_NAV.map((n) => ({ id: `nav-${n.id}`, label: n.label, hint: 'Ir para a página', icon: n.icon, run: () => setSection(n.id) })),
    { id: 'act-generate', label: 'Gerar agora', hint: 'Criar com o prompt atual', icon: Sparkles, run: () => setSection('create') },
    { id: 'act-finn', label: 'Usar Finn no composer', hint: 'Ativa o modo Com Finn', icon: Sparkles, run: () => { setSection('create'); setComposerMode('finn'); setFinnOpen(true); setFinnStreamMode('chat'); } },
    { id: 'act-recharge', label: 'Recarregar créditos', hint: 'Adicionar FNC', icon: CircleDollarSign, run: () => setSection('credits') },
    { id: 'act-brand', label: 'Editar Brand Kit', hint: 'Logo, cores e tom de voz', icon: Building2, run: () => setSection('brand') },
    { id: 'act-rail', label: railOpen ? 'Recolher menu' : 'Expandir menu', hint: 'Alternar barra lateral', icon: SlidersHorizontal, run: () => setRailOpen((o) => !o) },
    { id: 'act-shortcuts', label: 'Atalhos do teclado', hint: 'Ver todos os atalhos', icon: Command, run: () => setShortcutsOpen(true) },
  ], [railOpen]);

  const visible = useMemo(() => {
    if (section === 'image') return assets.filter((a) => a.kind === 'image');
    if (section === 'video') return assets.filter((a) => a.kind === 'video');
    return assets;
  }, [assets, section]);

  // Assets from the current generation batch, in batch order — mirrored into
  // the Finn chat so the user watches the creative being born from the chat.
  const liveAssets = useMemo(() => {
    if (liveAssetIds.length === 0) return [];
    const byId = new Map(assets.map((a) => [a.id, a] as const));
    return liveAssetIds.map((id) => byId.get(id)).filter((a): a is Asset => Boolean(a));
  }, [assets, liveAssetIds]);

  const isFactory = section === 'factory';
  const isLibrary = section === 'library';
  const isPage = section === 'templates' || section === 'brand' || section === 'credits';
  const showComposer = !isLibrary && !isFactory && !isPage;
  const showInspector = showComposer;
  const showFinnOverlay = showComposer && composerMode === 'finn' && finnOpen;
  const creditLow = credits < 50;

  const SECTION_TITLES: Record<SectionId, string> = {
    create: 'Criar', image: 'Image Lab', video: 'Video Lab', factory: 'Ad Factory',
    library: 'Biblioteca', templates: 'Templates', brand: 'Brand Kit', credits: 'Créditos',
  };
  const sectionGroup = NAV_GROUPS.find((g) => g.items.some((it) => it.id === section))?.group ?? 'Estúdio';

  return (
    <>
      <Head><title>AI Studio · Finn Business</title></Head>

      <Toaster
        position="bottom-center"
        toastOptions={{
          style: { background: 'var(--tw-color, #18181b)', color: '#f4f4f5', fontSize: 13, borderRadius: 12, border: '1px solid rgba(255,255,255,0.08)' },
          success: { iconTheme: { primary: '#a1a1aa', secondary: '#18181b' } },
        }}
      />

      <div className="fixed inset-0 flex bg-zinc-50 dark:bg-[#080809] text-zinc-900 dark:text-zinc-100">
        <Rail
          section={section}
          setSection={setSection}
          credits={credits}
          open={railOpen}
          setOpen={setRailOpen}
          onOpenPalette={() => setPaletteOpen(true)}
        />

        {/* center zone */}
        <div className="relative flex-1 flex flex-col min-w-0">
          {/* topbar — relative z-40 so the account dropdown layers above the canvas cards */}
          <header className="relative z-40 h-14 flex-shrink-0 px-3 sm:px-5 flex items-center justify-between border-b border-zinc-200 dark:border-white/[0.06] bg-white/70 dark:bg-[#0b0b0d]/70 backdrop-blur-xl">
            <div className="flex items-center gap-2 min-w-0">
              {/* mobile menu */}
              <button
                onClick={() => setMobileNav(true)}
                className="lg:hidden w-8 h-8 -ml-1 inline-flex items-center justify-center rounded-lg text-zinc-500 hover:bg-zinc-100 dark:hover:bg-white/[0.06] transition-colors flex-shrink-0"
                title="Menu"
              >
                <Menu style={{ width: 18, height: 18 }} />
              </button>
              {/* breadcrumb */}
              <span className="hidden sm:inline text-[12.5px] font-medium text-zinc-400">{sectionGroup}</span>
              <span className="hidden sm:inline text-zinc-300 dark:text-zinc-600">/</span>
              <h1 className="text-[15px] font-bold tracking-tight truncate" style={DISPLAY}>
                {SECTION_TITLES[section]}
              </h1>
              {!isFactory && !isPage && (
                <span className="px-1.5 h-5 inline-flex items-center rounded-md bg-zinc-100 dark:bg-white/[0.06] text-[10px] font-semibold text-zinc-500 dark:text-zinc-400 tabular-nums flex-shrink-0">
                  {isLibrary ? assets.filter((a) => a.state === 'done').length : visible.length}
                </span>
              )}
            </div>

            <div className="flex items-center gap-1.5 sm:gap-2">
              {demoMode && (
                <span className="hidden md:inline-flex items-center gap-1 h-8 px-2.5 rounded-lg bg-zinc-100 dark:bg-white/[0.05] border border-zinc-200 dark:border-white/[0.08] text-[11px] font-medium text-zinc-500 dark:text-zinc-400">
                  <Sparkles className="w-3 h-3" /> Demo
                </span>
              )}
              <button
                onClick={() => setSection('credits')}
                className={cn(
                  'hidden sm:flex items-center gap-1.5 h-8 px-2.5 rounded-lg border transition-colors',
                  creditLow
                    ? 'bg-amber-50 dark:bg-amber-500/[0.06] border-amber-200 dark:border-amber-500/20'
                    : 'bg-zinc-50 dark:bg-white/[0.03] border-zinc-200 dark:border-white/[0.06] hover:border-zinc-300 dark:hover:border-white/[0.12]',
                )}
              >
                <CircleDollarSign className={cn('w-3.5 h-3.5', creditLow ? 'text-amber-500' : 'text-zinc-400')} />
                <span className={cn(
                  'text-[12px] font-semibold tabular-nums',
                  creditLow ? 'text-amber-600 dark:text-amber-400' : 'text-zinc-700 dark:text-zinc-200',
                )}>{credits.toLocaleString('pt-BR')}</span>
                <span className={cn('text-[9px]', creditLow ? 'text-amber-400' : 'text-zinc-400')}>FNC</span>
              </button>

              {/* mobile inspector toggle */}
              {showComposer && (
                <button
                  onClick={() => setMobileInspector(true)}
                  className="lg:hidden w-8 h-8 inline-flex items-center justify-center rounded-lg border border-zinc-200 dark:border-white/[0.08] text-zinc-600 dark:text-zinc-300 hover:bg-zinc-50 dark:hover:bg-white/[0.04] transition-colors"
                  title="Ajustes"
                >
                  <SlidersHorizontal className="w-4 h-4" />
                </button>
              )}

              <ThemeToggle />

              {/* Finn toggle */}
              <button
                onClick={() => { setSection('create'); setComposerMode('finn'); setFinnOpen(true); setFinnStreamMode('chat'); }}
                title="Usar Finn no composer"
                className={cn(
                  'h-8 pl-2 pr-2.5 inline-flex items-center gap-1.5 rounded-lg border text-[12px] font-semibold transition-all',
                  composerMode === 'finn'
                    ? 'bg-emerald-600 dark:bg-emerald-500 border-emerald-600 dark:border-emerald-500 text-white shadow-sm'
                    : 'border-zinc-200 dark:border-white/[0.08] text-zinc-700 dark:text-zinc-200 hover:bg-zinc-50 dark:hover:bg-white/[0.04]',
                )}
              >
                <Sparkles className={cn('w-3.5 h-3.5', showFinnOverlay && 'animate-pulse')} />
                <span className="hidden sm:inline">Finn</span>
                {composerMode !== 'finn' && <span className="hidden sm:inline-block w-1.5 h-1.5 rounded-full bg-emerald-500 ml-0.5" />}
              </button>

              <AccountMenu
                email={userEmail}
                onShortcuts={() => setShortcutsOpen(true)}
                onSettings={() => toast('Configurações em breve', { icon: '⚙️' })}
              />
            </div>
          </header>

          <StudioFinnOverlay
            open={showFinnOverlay}
            active={worklogActive}
            messages={finnMessages}
            mode={finnStreamMode}
            steps={worklog}
            assets={assets}
            liveAssets={liveAssets}
            userEmail={userEmail}
            input={prompt}
            disabled={refining || worklogActive}
            onInputChange={setPrompt}
            onSubmit={(opts) => void handleGenerate(opts)}
            onNewChat={startNewStudioFinnConversation}
            onClose={() => setFinnOpen(false)}
            onOpenAsset={handleOpenAsset}
            onDeleteAsset={handleDelete}
            onToggleFavAsset={handleToggleFav}
            onRetryAsset={(asset) => {
              setAssets((prev) => prev.map((x) => x.id === asset.id ? { ...x, state: 'generating', progress: 10, error: undefined } : x));
              void resolveAsset(asset.id, asset.prompt, asset.ratio, asset.kind);
            }}
            onAdjustAsset={handleAdjustAsset}
            historyOpen={finnHistoryOpen}
            onToggleHistory={() => setFinnHistoryOpen((o) => !o)}
          />

          {showFinnOverlay && (
            <StudioFinnHistoryPanel
              open={finnHistoryOpen}
              conversations={finnConversations}
              activeId={finnConversationId}
              onSelect={loadStudioFinnConversation}
              onDelete={deleteStudioFinnConversation}
              onNew={startNewStudioFinnConversation}
              onClose={() => setFinnHistoryOpen(false)}
            />
          )}

          {/* content area */}
          <>
            {/* scroll area */}
            <div className="flex-1 overflow-y-auto">
              <div className="max-w-5xl mx-auto px-5 py-5">
                {/* live thinking trace — compact collapsed bar above cards */}
                {showComposer && worklog.length > 0 && !showFinnOverlay && (
                  <ThinkingTrace
                    steps={worklog}
                    active={worklogActive}
                    expanded={worklogExpanded}
                    onToggle={() => setWorklogExpanded((e) => !e)}
                  />
                )}

                {section === 'templates' ? (
                  <TemplatesView onUse={handleUseTemplate} />
                ) : section === 'brand' ? (
                  <BrandKitView brand={brand} setBrand={setBrand} demoMode={demoMode} />
                ) : section === 'credits' ? (
                  <CreditsView credits={credits} demoMode={demoMode} onRecharge={handleRecharge} />
                ) : isLibrary ? (
                  <LibraryView assets={assets} onOpen={handleOpenAsset} onDelete={handleDelete} onToggleFav={handleToggleFav} onRetry={handleRetryAsset} />
                ) : isFactory ? (
                  <FactoryView />
                ) : visible.length === 0 && section === 'create' && worklog.length === 0 ? (
                  <EmptyCanvas onPreset={(h) => setPrompt(h)} />
                ) : visible.length === 0 && section === 'create' ? (
                  null
                ) : visible.filter((a) => a.state === 'done').length === 0 && visible.length === 0 && worklog.length === 0 && (section === 'image' || section === 'video') ? (
                  <SectionEmpty kind={kind} onCreate={() => setSection('create')} onFinn={() => { setSection('create'); setComposerMode('finn'); }} />
                ) : visible.length === 0 && (section === 'image' || section === 'video') ? (
                  null
                ) : (
                  <div className="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3 pb-4 items-start">
                    <AnimatePresence mode="popLayout">
                      {visible.map((a) => (
                        <GenerationCard
                          key={a.id}
                          asset={a}
                          onOpen={() => a.state === 'done' && handleOpenAsset(a)}
                          onDelete={() => handleDelete(a.id)}
                          onToggleFav={a.state === 'done' ? () => handleToggleFav(a.id) : undefined}
                          onRetry={() => handleRetryAsset(a)}
                        />
                      ))}
                    </AnimatePresence>
                  </div>
                )}
              </div>
            </div>

            {/* composer dock */}
            {showComposer && (
              <div className="flex-shrink-0 px-5 pb-5 pt-2 bg-gradient-to-t from-zinc-50 dark:from-[#080809] via-zinc-50/90 dark:via-[#080809]/90 to-transparent">
                <div className="max-w-3xl mx-auto">
                  <Composer
                    kind={kind}
                    model={activeModel}
                    setModel={setActiveModel}
                    ratio={ratio}
                    setRatio={setRatio}
                    prompt={prompt}
                    setPrompt={setPrompt}
                    refImages={refImages}
                    onAddRefs={addRefs}
                    onRemoveRef={removeRef}
                    onGenerate={handleGenerate}
                    mode={composerMode}
                    setMode={setComposerMode}
                    refining={refining}
                    refinedPrompt={refinedPrompt}
                    onClearRefined={() => setRefinedPrompt(null)}
                    history={history}
                    onClearHistory={clearHistory}
                  />
                </div>
              </div>
            )}
          </>
        </div>

        {/* inspector — hidden when Finn is open */}
        {showInspector && (
          <Inspector
            style={style} setStyle={setStyle}
            brand={brand} setBrand={setBrand}
            count={count} setCount={setCount}
            refImages={refImages} onAddRefs={addRefs} onRemoveRef={removeRef}
          />
        )}

      </div>

      {/* mobile rail drawer */}
      <AnimatePresence>
        {mobileNav && (
          <>
            <motion.div
              initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }}
              className="fixed inset-0 z-[55] bg-black/40 backdrop-blur-sm lg:hidden"
              onClick={() => setMobileNav(false)}
            />
            <motion.div
              initial={{ x: -260 }} animate={{ x: 0 }} exit={{ x: -260 }}
              transition={{ type: 'spring', stiffness: 380, damping: 38 }}
              className="fixed inset-y-0 left-0 z-[55] lg:hidden"
            >
              <Rail
                mobile
                section={section}
                setSection={(s) => { setSection(s); setMobileNav(false); }}
                credits={credits}
                open
                setOpen={() => setMobileNav(false)}
                onOpenPalette={() => { setMobileNav(false); setPaletteOpen(true); }}
              />
            </motion.div>
          </>
        )}
      </AnimatePresence>

      {/* mobile inspector sheet */}
      <InspectorSheet
        open={mobileInspector && showComposer}
        onClose={() => setMobileInspector(false)}
        style={style} setStyle={setStyle}
        brand={brand} setBrand={setBrand}
        count={count} setCount={setCount}
        refImages={refImages} onAddRefs={addRefs} onRemoveRef={removeRef}
      />

      <DetailDrawer asset={open} onClose={() => setOpen(null)} onRemix={handleRemix} onToggleFav={handleToggleFav} />
      <CommandPalette open={paletteOpen} onClose={() => setPaletteOpen(false)} actions={paletteActions} />
      <ShortcutsModal open={shortcutsOpen} onClose={() => setShortcutsOpen(false)} />
    </>
  );
}
