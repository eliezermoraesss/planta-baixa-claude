# 🏠 Planta da Casa 3D — versão Claude

Passeio virtual 3D da planta da casa: casa térrea de **66 m²** em terreno de **10 m × 20 m** (planta da construtora). Esta é a versão gerada no **Claude** — leve, direta e de abertura rápida, em um único arquivo HTML.

🌐 **Site publicado:** https://casa-planta-3d-claude.vercel.app

## A planta

Garagem, entrada, sala de estar, sala de jantar, cozinha com península, lavanderia externa, hall, três dormitórios (sendo uma suíte), banheiro social e banheiro da suíte — todos mobiliados, com muros, portão e carro na garagem.

## Recursos desta versão

- 🚶 **Caminhar em primeira pessoa** pelos cômodos, com colisão nas paredes e nos móveis
- 🛸 **Vista aérea** orbitável (arrastar para girar, scroll/joystick para zoom)
- 🏠 **Liga/desliga o teto** (laje) para ver a planta por cima
- 📍 **Botões de atalho** para pular direto para cada ambiente (garagem, salas, cozinha, lavanderia, hall, dormitórios, suíte e quintal)
- 🏷️ **HUD** mostrando o nome do cômodo onde você está
- 📱 **Controles mobile**: dedo na metade esquerda da tela anda, na metade direita olha ao redor
- ⌨️ **Controles desktop**: `W A S D` ou setas para andar, arrastar o mouse para olhar, `Shift` para correr

## Como rodar localmente

É um site estático de arquivo único — não precisa instalar nada:

```bash
# opção 1: abrir direto no navegador
open index.html

# opção 2: servidor estático simples
python3 -m http.server 8000
# depois acesse http://localhost:8000
```

## Tecnologia

- HTML + CSS + JavaScript puro, sem build
- [Three.js](https://threejs.org/) (r128) carregado via CDN (cdnjs) — **é preciso internet** para o 3D renderizar; sem a CDN a página carrega, mas o tour não abre
- Geometria, móveis e colisões gerados por código, em escala real (metros)

## Outras versões do mesmo projeto

- **Versão Gemini** (completa: dia/noite, teleporte, D-pad): https://casa-planta-3d-gemini.vercel.app
- **Versão Muse** (juntando o melhor das duas): https://casa-planta-3d-muse.vercel.app
