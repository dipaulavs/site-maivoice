# Criar Landing Page - mAI Voice

Crie um site landing page COMPLETO em um único arquivo HTML chamado `index.html`.

## Sobre o Produto: mAI Voice

**Nome:** mAI Voice
**Tagline:** "Não digite, apenas fale"
**O que faz:** App macOS de transcrição por voz usando IA (Groq Whisper + Llama 3.3 70B)

**Funcionalidades principais:**
- Atalho global ⌘+Y para gravar
- Transcrição instantânea com IA
- Correção automática de pontuação e formatação
- Cola automaticamente o texto transcrito (Cmd+V)
- Funciona em qualquer app (Slack, WhatsApp, Email, etc)
- 100% offline após transcrição
- Menu bar discreto

## Design Requirements

**ESTILO:** Dark mode elegante, inspirado em wisprflow.ai
**CORES:**
- Background: #0A0A0F (quase preto)
- Texto principal: #FFFFFF
- Texto secundário: #8A8A8A
- Accent: #6366F1 (indigo/purple)
- Accent hover: #818CF8
- Cards: #1A1A2E com borda sutil

**TIPOGRAFIA:**
- Font: Inter (Google Fonts)
- Headings: bold, grande
- Body: regular, legível

## Estrutura das Seções

### 1. Hero Section
- Logo "mAI Voice" (pode ser texto estilizado)
- Headline: "Não digite, apenas fale"
- Subheadline: "Transcrição por voz com IA para macOS. 4x mais rápido que digitar."
- Botão CTA: "Baixar Grátis para Mac" (com ícone Apple)
- Badge: "⌘+Y para gravar"

### 2. Demo Visual
- Animação mostrando: Fala → Texto polido
- Antes: "é... então tipo... eu queria falar sobre..."
- Depois: "Gostaria de discutir sobre..."

### 3. Funcionalidades (3-4 cards)
Card 1: "⚡ Transcrição Instantânea" - Groq Whisper processa em segundos
Card 2: "✨ IA que Entende Você" - Llama 3.3 70B corrige pontuação e formatação
Card 3: "🎯 Cola Automático" - Texto vai direto para onde você está
Card 4: "🌍 Funciona em Qualquer App" - Slack, WhatsApp, Email, Notes...

### 4. Como Funciona (3 passos)
1. Aperte ⌘+Y
2. Fale naturalmente
3. Texto pronto e colado

### 5. Por que mAI Voice?
- 4x mais rápido que digitar
- Sem erros de digitação
- Pontuação perfeita
- Funciona offline
- Privacidade total

### 6. Testimonials (2-3 fake mas realistas)
- "Mudou minha forma de responder emails" - Dev @Startup
- "Finalmente voice-to-text que funciona de verdade" - Writer

### 7. Download CTA
- Botão grande "Baixar mAI Voice Grátis"
- "Requer macOS 14+"
- Links: GitHub

### 8. Footer
- © 2024 mAI Voice
- Links: GitHub | Privacidade

## Technical Requirements
- HTML5 semântico
- CSS inline (dentro de <style>)
- Responsivo (mobile-first)
- Smooth scroll
- Animações CSS sutis (fade-in on scroll usando IntersectionObserver)
- Ícones usando emojis ou SVG inline
- SEM dependências externas além de Google Fonts
