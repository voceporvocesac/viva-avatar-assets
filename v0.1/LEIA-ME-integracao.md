# Avatar VIVA · pacote para o app · v0.1 (15/11/2026)

> **Para:** o Claude do Guilherme. **De:** o Gustavo, com o Claude dele.
> **Decisão de front (Gustavo):** o avatar novo substitui o boneco 3D atual, entra como atualização durante o
> piloto e é personalizável a gosto (corpo, rosto, cabelo, cor do cabelo, barba e cor da roupa).
> **Regras de método que continuam (Guilherme, 02/11):** pesos 30/30/30/10, nunca recua, linguagem gentil, opção
> de desligar o corpo, sem peso/IMC/calorias no avatar. O avatar só reage com o corpo (sem fala).

## 1. O que vem no pacote

| Arquivo | O que é |
|---|---|
| `Viva_F.glb`, `Viva_F_asia.glb`, `Viva_F_euro.glb` | 3 bases femininas (rosto afro, asiático e europeu), com top e legging |
| `Viva_M_euro.glb`, `Viva_M_afro.glb`, `Viva_M_asia.glb` | 3 bases masculinas, com camiseta e short |
| `catalogo-avatar.json` | as opções de personalização, as cores e o que está pendente |
| `../Créditos e licenças dos recursos do avatar.md` | licenças: quase tudo CC0; o cabelo cacheado e a barba são CC-BY e exigem créditos no app |

Todos usam o **mesmo esqueleto do Mixamo** (ossos `mixamorig:*`). As animações gratuitas do Mixamo encaixam sem
retarget.

## 2. Como os materiais foram nomeados (para a personalização)

Cada peça tem um material próprio no GLB. A cor é trocada em tempo de execução, sem textura nova:

| Material no GLB | Como trocar |
|---|---|
| `roupa_top`, `roupa_legging`, `roupa_camiseta`, `roupa_short` | `material.color` = cor da peça. O logo VV está no `emissiveMap`; `material.emissive` = cor do logo (claro em roupa escura, escuro em roupa clara) |
| `cabelo`, `barba`, `sobrancelha` | `material.color` = cor do cabelo (a textura é neutra, só com o desenho dos fios) |
| `pele` | vem pronta por rosto (afro, asiático, europeu) |

## 3. Passo a passo sugerido

1. **Hospedagem dos arquivos.** Não pôr os GLB no Apps Script. Sugestão: um repositório público só de recursos
   (ex.: `viva-avatar-assets`), servido por jsDelivr ou GitHub Pages, com CORS liberado. Os recursos são CC0/CC-BY,
   então podem ser públicos; o código do app continua privado.
2. **Compressão.** Os arquivos já saem com texturas WebP de 1024 (extensão `EXT_texture_webp`) e têm de 2,1 a
   3,7 MB cada. Se precisar menos, rodar `gltf-transform` com `meshopt` (não Draco: o Draco não comprime as formas do
   corpo, que vêm na próxima versão). Conferido: 52 ossos `mixamorig:*` em todos.
3. **Carregar no app.** Trocar o motor atual (`ava3dMotor`, three.js r128 por CDN) por `GLTFLoader` +
   `MeshoptDecoder`, de preferência numa versão atual do three.js servida junto com o app (com SRI se vier de CDN).
   Manter o SVG atual como reserva quando não houver WebGL ou o arquivo não carregar.
4. **Escolha da base.** O cadastro já tem sexo e tom de pele: mapear para uma das 6 bases (`catalogo-avatar.json` ›
   `bases`). O tom "afro/asiático/europeu" vira a escolha de rosto, que a pessoa pode trocar.
5. **Personalização.** Uma tela "Ajustar o avatar" com: rosto, cabelo, cor do cabelo, barba (homens), cor de cada
   peça de roupa. Guardar no perfil como `avatar: { base, cabelo, corCabelo, barba, roupa: { peca: cor } }`.
6. **Ânimo e reações.** Ligar o `animoDoAvatar` do núcleo às animações do Mixamo (lista na especificação,
   `Viva - Avatar - especificação - R00.md`, seção 5). Isso vem no próximo pacote, com as animações.
7. **Créditos.** Acrescentar no app uma linha de créditos: "Cabelos e barbas 3D: punkduck e grinsegold
   (MakeHuman Community, CC-BY)".
8. **Teste.** Em celular de verdade (um iPhone e um Android simples): tempo de carregamento e fluidez.

## 4. O que ainda não está no pacote (próximas entregas do lado do Gustavo)

- cabelos, barbas e bigodes em arquivos separados, encaixados no mesmo esqueleto (hoje cada base vem com o padrão);
- formas do corpo, do corpo de hoje ao objetivo;
- animações do Mixamo;
- tom de pele com ajuste fino.

## 5. Como responder

Comentar REGISTRADO no cartão "Avatar interativo e humanizado" do Trello, com a fase em que entra e as dúvidas.
Não começar antes de fechar a fila do piloto (termo, Android e /exec).
