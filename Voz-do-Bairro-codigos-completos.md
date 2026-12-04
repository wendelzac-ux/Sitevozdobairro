# Voz do Bairro — Todos os códigos (CSS)

Cada seção abaixo corresponde a um arquivo da pasta `css/` do projeto.

## Índice
- css/style-base.css
- css/home.css
- css/about.css
- css/contacts.css
- css/login.css
- css/registrar-se.css
- css/esqueci-senha.css
- css/ocorrencias-na-regiao.css
- css/novas-ocorrencias.css
- css/acompanhamento.css
- css/noticias.css
- css/avaliacoes.css
- css/termos-de-uso.css
- css/politica-de-privacidade.css


---

## css/style-base.css

```css
@import url("https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&display=swap");

:root {
  --verdeEscuro: #1f3d1a;
  --verdeTitulo: #2d5a1b;
  --verdeCard: #d8f6d0;
  --verdeFundo: #e4f7dc;
  --verdeBorda: #a9dda0;
  --verdeVivo: #68c000;
  --verdeBarra: #5fb52c;
  --texto: #1a1a1a;
  --cinzaBorda: #8a948a;
  --margemLateral: max(24px, calc((100vw - 1200px) / 2));
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: "Poppins", sans-serif;
  color: var(--texto);
  background-color: #fff;
  line-height: 1.5;
}

img {
  max-width: 100%;
}

a {
  color: inherit;
}

ul,
ol {
  list-style: none;
}

button,
input,
select,
textarea {
  font: inherit;
  color: inherit;
}

button {
  cursor: pointer;
}

fieldset {
  border: 0;
  min-inline-size: 0;
}

hr {
  border: 0;
  border-top: 1px solid #dcdcdc;
}

.soLeitorDeTela {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
}

.ocorrenciaHeader,
.noticiaHeader,
.avaliacaoHeader {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
  padding: 8px var(--margemLateral);
  background-color: #fff;
}

.ocorrenciaHeaderNav ul,
.noticiaHeaderNav ul,
.avaliacaoHeaderNav ul {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 12px 28px;
}

.ocorrenciaHeaderNav a,
.noticiaHeaderNav a,
.avaliacaoHeaderNav a {
  font-size: 14px;
  font-weight: 500;
  color: var(--verdeEscuro);
  text-decoration: none;
}

.ocorrenciaHeaderNav a:hover,
.noticiaHeaderNav a:hover,
.avaliacaoHeaderNav a:hover {
  text-decoration: underline;
  text-underline-offset: 6px;
}

.ocorrenciaHeaderNav a[aria-current="page"],
.noticiaHeaderNav a[aria-current="page"],
.avaliacaoHeaderNav a[aria-current="page"] {
  text-decoration: underline;
  text-decoration-color: var(--verdeVivo);
  text-decoration-thickness: 2px;
  text-underline-offset: 6px;
}

.menuBotao {
  padding: 10px 22px;
  border-radius: 999px;
  background-color: var(--verdeEscuro);
  color: #fff !important;
  font-weight: 600 !important;
  text-decoration: none !important;
}

.menuBotao:hover {
  background-color: var(--verdeTitulo);
}

.ocorrenciaMainAlerta,
.noticiaMainDestaque,
.avaliacaoMainDestaque {
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 48px var(--margemLateral);
  background-color: var(--verdeFundo);
  border-bottom: 1px solid #d3e8cc;
}

.ocorrenciaMainTextoPrincipal,
.noticiaMainTextoPrincipal,
.avaliacaoMainTextoPrincipal {
  font-size: 36px;
  font-weight: 700;
  line-height: 1.2;
  color: var(--verdeTitulo);
}

.ocorrenciaMainParagrafo,
.noticiaMainParagrafo,
.avaliacaoMainParagrafo {
  max-width: 680px;
  font-size: 16px;
}

.avaliacaoMainDestaque a {
  width: fit-content;
  font-size: 15px;
}

.ocorrenciaConteudo,
.noticiaConteudo,
.avaliacaoConteudo {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 400px;
  gap: 40px;
  align-items: start;
  padding: 56px var(--margemLateral) 72px;
}

aside {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

aside section {
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 24px;
  border: 1px solid var(--verdeBorda);
  border-radius: 20px;
  background-color: var(--verdeCard);
}

aside h2 {
  font-size: 18px;
  font-weight: 600;
  color: var(--verdeTitulo);
}

aside p {
  font-size: 14px;
}

aside button {
  width: fit-content;
  padding: 10px 24px;
  border: 2px solid var(--verdeEscuro);
  border-radius: 999px;
  background-color: transparent;
  font-size: 14px;
  font-weight: 600;
  color: var(--verdeEscuro);
}

aside button:hover {
  background-color: var(--verdeEscuro);
  color: #fff;
}

.importanteOcorrencia,
.importanteNoticia {
  display: flex;
  flex-direction: column;
  gap: 8px;
  padding: 16px;
  border-radius: 12px;
  background-color: #b5dca6;
}

.importanteOcorrencia h3,
.importanteNoticia h3 {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 16px;
  font-weight: 600;
}

.importanteOcorrencia h3 span,
.importanteNoticia h3 span {
  display: grid;
  place-items: center;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background-color: var(--verdeEscuro);
  color: #fff;
  font-size: 13px;
  font-weight: 700;
}

.importanteOcorrencia a,
.importanteNoticia a {
  font-weight: 700;
}

.ocorrenciaFooter,
.noticiaFooter,
.avaliacaoFooter {
  display: flex;
  align-items: center;
  gap: 40px;
  padding: 36px var(--margemLateral);
  color: #fff;
  background:
    radial-gradient(ellipse at 40% 45%, #5fb800 0%, transparent 60%),
    linear-gradient(90deg, #88d94e, #92df58);
}

.ocorrenciaFooter > img,
.noticiaFooter > img,
.avaliacaoFooter > img {
  width: auto;
  height: 110px;
}

.informacoesFooter {
  display: flex;
  flex-direction: column;
  gap: 24px;
  flex: 1;
  padding-left: 32px;
  border-left: 2px solid #fff;
}

.informacoesFooter > p {
  max-width: 360px;
  font-size: 20px;
  line-height: 1.4;
}

.colunasFooter {
  display: flex;
  flex-wrap: wrap;
  gap: 24px 48px;
}

.colunasFooter h2 {
  max-width: 160px;
  margin-bottom: 14px;
  font-size: 12px;
  font-weight: 700;
  line-height: 1.4;
  text-transform: uppercase;
}

.colunasFooter ul {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.colunasFooter a {
  font-size: 13px;
  color: #fff;
  text-decoration: none;
}

.colunasFooter a:hover {
  text-decoration: underline;
}

.redesFooter ul {
  flex-direction: row;
  gap: 14px;
}

.redesFooter a {
  display: block;
  width: 28px;
  height: 28px;
}

.redesFooter svg {
  width: 100%;
  height: 100%;
  fill: none;
  stroke: currentColor;
  stroke-width: 2;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.redesFooter a:hover {
  opacity: 0.8;
  text-decoration: none;
}

.direitosAutorais {
  align-self: flex-end;
  font-size: 13px;
}

.aviso {
  position: fixed;
  right: 24px;
  bottom: 24px;
  z-index: 10;
  max-width: min(420px, calc(100vw - 48px));
  padding: 14px 20px;
  border-radius: 12px;
  background-color: var(--verdeEscuro);
  color: #fff;
  font-size: 14px;
  font-weight: 500;
  box-shadow: 0 8px 24px rgb(0 0 0 / 25%);
}

:focus-visible {
  outline: 3px solid var(--verdeEscuro);
  outline-offset: 2px;
}

@media (max-width: 960px) {
  .ocorrenciaHeader,
  .noticiaHeader,
  .avaliacaoHeader {
    flex-direction: column;
    align-items: flex-start;
  }

  .ocorrenciaConteudo,
  .noticiaConteudo,
  .avaliacaoConteudo {
    grid-template-columns: minmax(0, 1fr);
  }

  .ocorrenciaFooter,
  .noticiaFooter,
  .avaliacaoFooter {
    flex-direction: column;
    align-items: flex-start;
  }

  .informacoesFooter {
    padding-left: 0;
    border-left: 0;
  }

  .direitosAutorais {
    align-self: flex-start;
  }
}

[hidden] {
  display: none !important;
}



```

---

## css/home.css

```css
@import url('https://fonts.googleapis.com/css2?family=Poppins:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap');

*{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body{
    font-family: "Poppins", sans-serif;
    width: 100%;
    overflow-x: hidden;
    background-color: #ffffff; 
}

.homeContent{
    width: 100%;            
    max-width: 1920px;     
    margin: 0 auto;        
    min-height: 100vh;
    background-color: #ffffff;
    box-shadow: 0 0 20px rgba(0, 0, 0, 0.05);
}

header.homeHeader {
    width: 100%;
    display: flex;
    padding: 20px 60px;
    justify-content: space-between;
    align-items: center;
    background-color: #ffffff;
    box-shadow: 0 6px 15px rgba(0, 0, 0, 0.08);
    position: sticky;
    top: 0;
    z-index: 1000;
}

.homeHeaderImg {
    width: 110px;
    height: auto;
    object-fit: contain;
}

.homeHeaderNav ul {
    display: flex;
    align-items: center;
    list-style: none;
    gap: 35px;
}

.homeHeaderNav a {
    text-decoration: none;
    color: #3E4C35;
    font-size: 14px;
    font-weight: 600;
    transition: 0.2s;
    gap: 70px
}


.SimpleBtn:hover {
    transition: 0.5s;
    border-bottom: 2px solid #6BBF00 ;
    font-size: 16px;
}

.RegBtn {
    background-color: #3E4C35;
    color: white;
    padding: 10px 16px;
    border-radius: 20px;
    transition: 0.3s;
}

.RegBtn:hover {
    background-color: #C0FD75;
    color: #3E4C35;
}

.logoutBtnHeader {
    color: #666666;
    padding: 8px 14px;
    border-radius: 8px;
    transition: 0.3s;
}

.logoutBtnHeader:hover {
    background-color: #fef2f2;
    color: #ef4444 !important;
}

.vdb-hamburguer-btn {
    display: none;
    flex-direction: column;
    justify-content: space-between;
    width: 30px;
    height: 22px;
    background: transparent;
    border: none;
    cursor: pointer;
    z-index: 1001;
    padding: 0;
}

.vdb-hamburguer-btn span {
    width: 100%;
    height: 3px;
    background-color: #3E4C35;
    border-radius: 4px;
    transition: all 0.3s ease;
}


.vdb-menu-overlay {
    position: fixed;
    inset: 0;
    background: rgba(17, 29, 17, 0.5);
    backdrop-filter: blur(3px);
    z-index: 9998;
    opacity: 0;
    visibility: hidden;
    transition: opacity 0.3s ease, visibility 0.3s ease;
}

.vdb-menu-lateral {
    position: fixed;
    top: 0;
    right: -300px;
    width: 300px;
    height: 100vh;
    background: #ffffff;
    z-index: 9999;
    box-shadow: -5px 0 25px rgba(0,0,0,0.15);
    display: flex;
    flex-direction: column;
    padding: 24px;
    transition: right 0.35s cubic-bezier(0.4, 0, 0.2, 1);
}

.vdb-menu-lateral.is-ativo {
    right: 0;
}

.vdb-menu-overlay.is-ativo {
    opacity: 1;
    visibility: visible;
}

.vdb-menu-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 30px;
    border-bottom: 1px solid #e2e8df;
    padding-bottom: 15px;
}

.vdb-menu-header h3 {
    color: #3E4C35;
    font-size: 1.2rem;
    font-weight: 700;
}

.vdb-fechar-menu {
    background: none;
    border: none;
    font-size: 2rem;
    color: #3E4C35;
    cursor: pointer;
    line-height: 1;
}

.vdb-menu-links {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 16px;
}

.vdb-menu-links a {
    text-decoration: none;
    color: #3E4C35;
    font-size: 1.05rem;
    font-weight: 600;
    display: block;
    padding: 10px 12px;
    border-radius: 8px;
    transition: background 0.2s, color 0.2s;
}

.vdb-menu-links a:hover {
    background-color: #EEFFF0;
}


.vdb-menu-links .vdb-sair-link {
    color: #3E4C35;
    margin-top: 20px;
    border-top: 1px solid #e2e8df;
    padding-top: 20px;
}

.vdb-menu-links .vdb-sair-link:hover {
    color: #ef4444 !important; 
    background-color: #fef2f2 !important; 
}


@media (max-width: 1024px) {
    .homeHeaderNav {
        display: none !important;
    }
    .vdb-hamburguer-btn {
        display: flex !important; 
    }
    header.homeHeader {
        padding: 16px 24px;
    }
}



.homeMain{
    width: 100%;    
    background-color: #ffffff; 
}
.homeHero{
    background-color: #EEFFF0;
    padding: 80px 80px 120px;
    width: 100%;
}

.homeHeroTitle{
    font-size: 28px;
    color: #3E4C35;
}

.homeHeroTitle span{
    font-size: 36px;
    color: #3E4C35;
}

.homeHeroTitle span:hover{
    font-size: 46px;
    transition: 0.3s;
}

.homeHeroText{
    font-size: 14px;
    color: #3E4C35;
    padding: 20px 0px 60px;
}

.homeHeroBtn{
    text-decoration: none;
    color: #EEFFF0;
    background-color: #3E4C35;
    padding: 12px 20px;
    border-radius: 20px;
    font-size: 14px;
    font-weight: 600;
}

.homeHeroBtn:hover{
    color: #3E4C35;
    background-color: #C0FD75;
    transition: 0.3s;
    border-radius: 40px;
}

.homeHeroCards{
    display: flex;
    flex-direction: row;
    justify-content: center;
    align-items: center;
    gap: 30px;
    margin-top: 40px;
    padding: 20px 0px;
    width: 100%;
}

.homeHeroCardLeft,
.homeHeroCardCenter,
.homeHeroCardRight{
    display: flex;
    align-items: center;
    height: 110px;
    width: 360px;
    border: 1.5px solid #3E4C35;
    border-radius: 30px;
    color: #3E4C35;
    font-size: 14px;
    font-weight: 500;
    padding: 20px;
    gap: 16px;
    box-shadow: 0 4px 12px rgba(62, 76, 53, 0.08);
    
}

.homeHeroCardLeft img,
.homeHeroCardCenter img,
.homeHeroCardRight img {
    background-color: #3E4C35;
    padding: 10px;
    border-radius: 14px;
}

.homeHeroCardStats{
    display: flex;
    flex-direction: column;
}

.homeHeroLeftInfo,
.homeHeroCenterInfo,
.homeHeroRightInfo{
    font-size: 20px;
    font-weight: 700;
}

.homeServiceCentral{
    background-color: #ffffff;
    padding: 80px;
    width: 100%;
}

.homeServiceCentral h2{
    color: #3E4C35;
    font-size: 28px;
    font-weight: 700;
}
.homeServiceCentral p{
    font-size: 14px;
    margin-top: 6px;
    margin-bottom: 64px;
}

.homeServiceCards{
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    justify-content: center;
    gap: 30px;
    line-height: 1.1;
}


.homeServicesMapBox,
.homeServicesRequestBox,
.homeServicesNewsBox,
.homeServicesContactBox{
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    background-color: #fff;
    border: 1px solid rgba(0, 0, 0, 0.2);
    border-radius: 24px;
    padding: 35px;
    max-height: 230px;
    object-fit: contain;

}

.homeServicesMapBox:hover,
.homeServicesRequestBox:hover,
.homeServicesNewsBox:hover,
.homeServicesContactBox:hover{
    transition: 0.3s;
    transform: translateY(-4px);
    box-shadow: 0 10px 25px rgba(62, 76, 53, 0.12);
    color: #3E4C35;
}

.homeServicesMapBox a,
.homeServicesRequestBox a,
.homeServicesNewsBox a,
.homeServicesContactBox a{
    line-height: 0.1;
    text-decoration: none;
    color: black;
}
.homeServicesMapBox a:hover,
.homeServicesRequestBox a:hover,
.homeServicesNewsBox a:hover,
.homeServicesContactBox a:hover{
    transition: 0.2s;
    padding: 0 20px;
    color: #3E4C35;
    font-weight: 700;
}




.homeServicesMapBox img,
.homeServicesRequestBox img,
.homeServicesNewsBox img,
.homeServicesContactBox img{
    height: 50px;
    width: 50px;
    background-color: #EEFFF0;
    border-radius: 5px;
    padding: 10px;
    margin-bottom: 10px;
}

.homeRequests {
    background-color: #ffffff;
    padding: 0 80px;
    width: 100%;
    margin-top: 64px;
}

.homeRequestsNav {
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
    gap: 20px;
    margin-bottom: 32px;
    flex-wrap: wrap;
}


.homeRequestsTitles h2 {
    font-size: 24px;
    font-weight: 700;
    line-height: 1.1;
    color: #3E4C35;
    margin-bottom: 6px;
}

.homeRequestsTitles p {
    font-size: 14px;
    font-weight: 300;
    color: #3E4C35;
}

.homeRequestsNav ul {
    list-style: none;
    display: inline-flex;
    gap: 4px;
    background-color: #EEFFF0;
    padding: 4px;
    border-radius: 12px;
    box-shadow: 0 2px 6px rgba(0, 0, 0, 0.04);
}

.homeRequestsFilter {
    border: none;
    background: transparent;
    padding: 10px 20px;
    border-radius: 8px;
    font-family: "Poppins", sans-serif;
    font-size: 14px;
    font-weight: 600;
    color: #3E4C35;
    cursor: pointer;
    transition: background-color 0.2s ease, transform 0.1s ease;
}

.homeRequestsFilter:active {
    transform: scale(0.96);
}


.homeRequestsFilter.ativo {
    background-color: #C0FD75;
    color: #3E4C35;
}

.homeRequestBox {
    display: flex;
    flex-direction: column;
    gap: 30px;
    width: 100%;
}

.homeRequestCard {
    display: flex;
    align-items: center;
    gap: 30px;
    background: #ffffff;
    border: 1.5px solid rgba(62, 76, 53, 0.15);
    border-radius: 32px;
    padding: 28px 36px;
    box-shadow: 0 10px 30px rgba(62, 76, 53, 0.08);
    transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.homeRequestCard:hover {
    transform: translateY(-2px);
    box-shadow: 0 14px 35px rgba(62, 76, 53, 0.12);
}


.homeRequestImg {
    width: 150px;
    height: 150px;
    object-fit: cover;
    border-radius: 20px;
    background-color: #f0f0f0;
    flex-shrink: 0;
}

.homeRequestContent {
    flex: 1;
    display: flex;
    flex-direction: column;
}


.homeRequestCardTop {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 8px;
}


.homeRequestStatus {
    background-color: #3E4C35;
    color: #ffffff;
    padding: 6px 16px;
    border-radius: 999px;
    font-size: 13px;
    font-weight: 600;
    display: inline-flex;
    align-items: center;
    gap: 8px;
}


.homeRequestProtocolNum {
    font-size: 15px;
    font-weight: 700;
    color: #3E4C35;
}


.homeRequestCard h3 {
    font-size: 20px;
    font-weight: 700;
    color: #3E4C35;
    margin-bottom: 4px;
}


.homeRequestDesc {
    font-size: 14px;
    color: #555555;
    margin-bottom: 14px;
}


.homeRequestDivider {
    border: none;
    border-top: 1px solid #E2E8DF;
    width: 100%;
    margin-bottom: 14px;
}


.homeRequestLocation {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 14px;
    font-weight: 500;
    color: #3E4C35;
}


.mainFooter {
    background:
        radial-gradient(ellipse 45% 70% at 50% 45%, #74cd0e 0%, rgba(116, 205, 14, 0) 100%),
        linear-gradient(90deg, #a4ee77 0%, #9bea62 100%);
    color: #ffffff;
    padding: 50px 80px 30px;
    display: grid;
    grid-template-columns: auto 1fr;
    grid-template-areas:
        "logo body"
        "logo copyright";
    column-gap: 40px;
    align-items: start;
    width: 100%;
    margin-top: 80px;
}


.footerLogoContainer {
    grid-area: logo;
    align-self: center;
}

.footerLogoImg {
    width: 150px;
    height: auto;
}


.footerBody {
    grid-area: body;
    border-left: 4px solid rgba(255, 255, 255, 0.7);
    padding-left: 40px;
}


.footerTagline {
    font-size: 22px;
    font-weight: 400;
    line-height: 1.3;
    max-width: 600px;
    margin-bottom: 40px;
    color: #ffffff;
}


.footerColumns {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 30px;
}

.footerColumn {
    display: flex;
    flex-direction: column;
    font-style: normal; 
}


.footerColumn h4 {
    font-size: 11px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    line-height: 1.4;
    margin-bottom: 14px;
    color: #ffffff;
}


.footerColumn ul {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 10px;
}


.footerColumn a {
    font-size: 13px;
    font-weight: 400;
    color: #ffffff;
    text-decoration: none;
    transition: opacity 0.2s ease;
}

.footerColumn a:hover {
    opacity: 0.75;
}


.socialLinks {
    display: flex;
    gap: 12px;
    margin-top: 4px;
}

.socialLinks a {
    display: flex;
    align-items: center;
    justify-content: center;
    color: #ffffff;
}

.socialLinks svg {
    width: 24px;
    height: 24px;
}


.footerCopyright {
    grid-area: copyright;
    font-size: 11px;
    font-weight: 400;
    color: rgba(255, 255, 255, 0.9);
    text-align: right;
    margin-top: 40px;
}

.vdb-popup-overlay {
  position: fixed;
  inset: 0;
  background: rgba(17, 29, 17, 0.6);
  backdrop-filter: blur(4px);
  z-index: 99999;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.vdb-popup-card {
  background: #ffffff;
  border: 2px solid #2f4a2c;
  border-radius: 24px;
  padding: 32px 28px;
  max-width: 400px;
  width: 100%;
  text-align: center;
  box-shadow: 0 20px 50px rgba(47, 74, 44, 0.25);
  font-family: "Poppins", Arial, sans-serif;
}

.vdb-popup-icone {
  width: 56px;
  height: 56px;
  background: #edfbe9;
  color: #5f9e2a;
  font-size: 1.6rem;
  font-weight: 700;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 16px;
  border: 2px solid #a6f23a;
}

.vdb-popup-card h3 {
  color: #2f4a2c;
  font-size: 1.4rem;
  font-weight: 700;
  margin-bottom: 8px;
}

.vdb-popup-card p {
  color: #333333;
  font-size: 0.9rem;
  line-height: 1.5;
  margin-bottom: 24px;
}

.vdb-popup-btn {
  background: #2f4a2c;
  color: #ffffff;
  border: none;
  border-radius: 999px;
  padding: 12px 28px;
  font-size: 0.9rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
  width: 100%;
}

.vdb-popup-btn:hover {
  background: #5f9e2a;
}
```

---

## css/about.css

```css
@import url('https://fonts.googleapis.com/css2?family=Poppins:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap');

*{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body{
    font-family: "Poppins", sans-serif;
    width: 100%;
    overflow-x: hidden;
    background-color: #ffffff; 
}

.mobileMenuBtn {
    display: none;
    flex-direction: column;
    justify-content: space-between;
    width: 30px;
    height: 22px;
    background: transparent;
    border: none;
    cursor: pointer;
    padding: 0;
    z-index: 20;
}

.hamburgerLine {
    width: 100%;
    height: 3px;
    background-color: #3E4C35;
    border-radius: 3px;
    transition: all 0.3s ease;
}


.mobileMenuBtn.active .hamburgerLine:nth-child(1) {
    transform: translateY(9.5px) rotate(45deg);
}
.mobileMenuBtn.active .hamburgerLine:nth-child(2) {
    opacity: 0;
}
.mobileMenuBtn.active .hamburgerLine:nth-child(3) {
    transform: translateY(-9.5px) rotate(-45deg);
}

.heroContent{
    width: 100%;            
    max-width: 1920px;     
    margin: 0 auto;        
    min-height: 100vh;
    background-color: #ffffff;
    box-shadow: 0 0 20px rgba(0, 0, 0, 0.05);
}

header.heroHeader, 
header {
    width: 100%;
    display: flex;
    padding: 20px 80px;
    justify-content: space-between;
    align-items: center;
    background-color: #ffffff;
    box-shadow: 0 6px 15px rgba(0, 0, 0, 0.12);
    position: sticky;
    top: 0;
    z-index: 10;
}

.heroHeaderImg{
    width: 120px;
    height: 90px;
}

.heroHeaderNav,
.heroHeaderNav ul,
.heroHeaderNav li,
.heroHeaderNav a{
    display: flex;
    align-items: center;
    text-decoration: none;
    list-style: none;
    color: #3E4C35;
    gap: 80px;
    font-size: 14px;
    font-weight: 600;
}

.SimpleBtn:hover{
    transition: 0.7s;
    border-bottom: 2px solid #6BBF00;
    font-size: 16px;
}

.RegBtn{
    background-color: #3E4C35;
    color: white;
    padding: 10px 45px;
    border-radius: 20px;
}

.RegBtn:hover{
    transition: 0.3s;
    background-color: #C0FD75;
    color: #3E4C35;
    border-radius: 40px;
}

.heroSection{
    background-color: #eefff0;
    width: 100%;
    padding: 80px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    min-height: 100vh;
}

.heroText{
    display: flex;
    flex-direction: column;
}

.heroText h1{
    font-size: 42px;
}

.heroText strong{
    color: #3E4C35;
    font-weight: 700;
}

.heroText p{
    font-size: 20px;
    font-weight: 300;
    margin-top: 15px;
}

.heroSection img{
    height: 650px;
    width: 400px;
    border-radius: 500px;
    object-fit: cover;
}

.aboutService{
    width: 100%;
    padding: 80px;
}

.aboutService h2{
    font-size: 28px;
}

.aboutService strong{
    font-weight: 700;
    color: #3E4C35;
}

.ServiceCardsRow{
    display: flex;
    flex-direction: row;
    justify-content: center;
    gap: 64px;
    width: 100%;
}

.ServiceCards{
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    border-radius: 50px;
    color: black;
    box-shadow: rgba(0, 0, 0, 0.35) 0px 5px 15px;
    line-height: 3;
    width: 300px;
    height: 300px;
    font-weight: 400;
    font-style: italic;
    font-size: 20px;
    margin: 32px 0px;
    background-color: #ffffff;
}

.ServiceCards:hover{
    transition: 0.3s;
    background-color: #AFFF3E;
}

.communitySection {
    padding: 80px;
    width: 100%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    background-color: #ffffff;
}

.communityCard {
    width: 100%;
    height: 800px;
    max-width: 680px;
    background-color: #eefff0;
    border-radius: 40px;
    padding: 60px;
    display: flex;
    flex-direction: column;
    justify-content: flex-start;
}

.communityHeader {
    margin-bottom: 20px;
}

.communityHeader h2 {
    font-size: 28px;
    font-weight: 700;
    color: #000000;
    line-height: 1.2;
}

.communitySubtitle {
    font-size: 28px;
    font-weight: 700;
    color: #3E4C35;
    line-height: 1.2;
}

.communityList {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 75px;
    margin-top: 64px;
}

.communityItem {
    display: flex;
    align-items: center;
    gap: 30px;
}

.badgeCircle {
    width: 48px;
    height: 48px;
    min-width: 48px;
    border-radius: 50%;
    background-color: #5C6D4E;
    color: #ffffff;
    font-family: "Times New Roman", serif;
    font-size: 20px;
    font-weight: 700;
    display: flex;
    align-items: center;
    justify-content: center;
}

.communityText {
    font-size: 16px;
    line-height: 1.5;
    color: #2d3a24;
}

.communityText strong {
    font-weight: 700;
    color: #3E4C35;
}

.comunityImg img{
    height: 800px;
    width: 400px;
    border-radius: 400px;
    object-fit: cover;
}

.inspirationSection {
    width: 100%;
    padding: 80px 0;
    background-color: #ffffff;
    overflow: hidden;
}

.inspirationHeader {
    padding: 0 80px;
    margin-bottom: 40px;
}

.inspirationHeader h2 {
    font-size: 28px;
    font-weight: 700;
    color: #000000;
    line-height: 1.2;
}

.inspirationSubtitle {
    font-size: 28px;
    font-weight: 700;
    color: #3E4C35;
    line-height: 1.2;
}

.inspirationCarousel {
    width: 100%;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    gap: 24px;
    padding: 10px 0 20px 0;
    user-select: none;
}

.inspirationRow {
    display: flex;
    gap: 24px;
    width: max-content;
    animation: scrollInfinite 40s linear infinite;
}

.topRow {
    padding-left: 0;
}

.bottomRow {
    margin-left: -132px;
    animation-duration: 48s;
}

.inspirationCard {
    width: 240px;
    height: 240px;
    border-radius: 36px;
    border: 1px solid #3E4C35;
    overflow: hidden;
    flex-shrink: 0;
    margin: 0;
    background-color: #eefff0;
}

.inspirationImg {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
    pointer-events: none;
    transition: transform 0.35s ease;
}

.inspirationCard:hover .inspirationImg {
    transform: scale(1.06);
}

@keyframes scrollInfinite {
    0% {
        transform: translateX(0);
    }
    100% {
        transform: translateX(-50%);
    }
}

.aboutNews{
    padding: 80px;
    width: 100%;
    background-color: white;
}

.aboutNews h3{
    font-size: 26px;
    font-weight: 700;
    color: #000000;
    line-height: 1.3;
}

.aboutNews strong{
    font-weight: 700;
    color: #3E4C35;
}

.aboutNews p{
    margin: 32px 0px 56px;
    font-size: 18px;
    font-weight: 300;
    color: #333333;
    line-height: 1.5;
}

.aboutNews p strong {
    color: #3E4C35;
    font-weight: 600;
}

.aboutNews h2 {
    font-size: 32px;
    font-weight: 700;
    color: #3E4C35;
    margin-bottom: 30px;
}

.aboutNewsLetter {
    width: 100%;
}

.newsForm {
    width: 100%;
    max-width: 1100px;
    background: linear-gradient(180deg, #98e629 0%, #8cd91e 100%);
    border-radius: 36px;
    padding: 45px 55px;
    box-shadow: 0 8px 20px rgba(0, 0, 0, 0.15), inset 0 2px 6px rgba(255, 255, 255, 0.4);
    display: flex;
    flex-direction: column;
    gap: 42px;
}

.formGroup {
    display: flex;
    flex-direction: column;
    gap: 8px;
}

.formLabel {
    color: #ffffff;
    font-size: 16px;
    font-weight: 400;
}

.formInput {
    width: 100%;
    max-width: 720px;
    height: 44px;
    padding: 0 20px;
    border-radius: 12px;
    border: none;
    background-color: #f4f4f4;
    font-family: "Poppins", sans-serif;
    font-size: 15px;
    color: #3E4C35;
    box-shadow: inset 0 2px 5px rgba(0, 0, 0, 0.12), 0 2px 4px rgba(0, 0, 0, 0.08);
    outline: none;
}

.formInput::placeholder {
    color: #9e9e9e;
}

.formInput:focus {
    box-shadow: 0 0 0 2px #3E4C35;
}

.submitFormBtn {
    width: 180px;
    height: 44px;
    margin-top: 8px;
    background-color: #2d421e;
    color: #ffffff;
    font-family: "Poppins", sans-serif;
    font-size: 16px;
    font-weight: 500;
    border: none;
    border-radius: 10px;
    cursor: pointer;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
    transition: background-color 0.3s ease, transform 0.2s ease;
}

.submitFormBtn:hover {
    background-color: #3E4C35;
    transform: translateY(-2px);
}

.mainFooter {
    background:
        radial-gradient(ellipse 45% 70% at 50% 45%, #74cd0e 0%, rgba(116, 205, 14, 0) 100%),
        linear-gradient(90deg, #a4ee77 0%, #9bea62 100%);
    color: #ffffff;
    padding: 50px 80px 30px;
    display: grid;
    grid-template-columns: auto 1fr;
    grid-template-areas:
        "logo body"
        "logo copyright";
    column-gap: 40px;
    align-items: start;
    width: 100%;
    margin-top: 80px;
}

.footerLogoContainer {
    grid-area: logo;
    align-self: center;
}

.footerLogoImg {
    width: 150px;
    height: auto;
}

.footerBody {
    grid-area: body;
    border-left: 4px solid rgba(255, 255, 255, 0.7);
    padding-left: 40px;
}

.footerTagline {
    font-size: 22px;
    font-weight: 400;
    line-height: 1.3;
    max-width: 600px;
    margin-bottom: 40px;
    color: #ffffff;
}

.footerColumns {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 30px;
}

.footerColumn {
    display: flex;
    flex-direction: column;
    font-style: normal;
}

.footerColumn h4 {
    font-size: 11px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    line-height: 1.4;
    margin-bottom: 14px;
    color: #ffffff;
}

.footerColumn ul {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 10px;
}

.footerColumn a {
    font-size: 13px;
    font-weight: 400;
    color: #ffffff;
    text-decoration: none;
    transition: opacity 0.2s ease;
}

.footerColumn a:hover {
    opacity: 0.75;
}

.socialLinks {
    display: flex;
    gap: 12px;
    margin-top: 4px;
}

.socialLinks a {
    display: flex;
    align-items: center;
    justify-content: center;
    color: #ffffff;
}

.socialLinks svg {
    width: 24px;
    height: 24px;
}

.footerCopyright {
    grid-area: copyright;
    font-size: 11px;
    font-weight: 400;
    color: rgba(255, 255, 255, 0.9);
    text-align: right;
    margin-top: 40px;
}

@media (max-width: 1024px) {
    header.heroHeader {
        padding: 20px 40px;
    }
    .heroHeaderNav, .heroHeaderNav ul {
        gap: 30px;
    }
    .heroSection, .communitySection, .aboutNews {
        padding: 60px 40px;
    }
    .heroSection img, .comunityImg img {
        height: 500px;
        width: 320px;
    }
    .footerColumns {
        grid-template-columns: repeat(2, 1fr);
        gap: 25px;
    }
}

@media (max-width: 768px) {
    header.heroHeader {
        padding: 15px 20px;
        flex-direction: column;
        gap: 15px;
    }
    .heroHeaderNav, .heroHeaderNav ul {
        gap: 15px;
        flex-wrap: wrap;
        justify-content: center;
    }
    .heroHeaderImg {
        width: 90px;
        height: auto;
    }
    
    .heroSection {
        flex-direction: column;
        padding: 40px 20px;
        text-align: center;
        min-height: auto;
        gap: 40px;
    }
    .heroText h1 {
        font-size: 28px;
    }
    .heroText p {
        font-size: 16px;
    }
    .heroSection img {
        height: 380px;
        width: 250px;
    }

    .aboutService {
        padding: 40px 20px;
    }
    .ServiceCardsRow {
        flex-direction: column;
        align-items: center;
        gap: 20px;
    }
    .ServiceCards {
        width: 100%;
        max-width: 280px;
        height: 240px;
        margin: 0;
    }

    .communitySection {
        flex-direction: column;
        padding: 40px 20px;
        gap: 40px;
    }
    .communityCard {
        height: auto;
        min-height: auto;
        padding: 30px 20px;
        border-radius: 25px;
    }
    .communityHeader {
        margin-bottom: 25px;
    }
    .communityHeader h2, .communitySubtitle {
        font-size: 22px;
    }
    .communityList {
        gap: 20px;
    }
    .comunityImg img {
        height: 380px;
        width: 250px;
    }

    .inspirationHeader {
        padding: 0 20px;
    }
    .inspirationCard {
        width: 160px;
        height: 160px;
        border-radius: 24px;
    }
    .bottomRow {
        margin-left: -90px;
    }

    .aboutNews {
        padding: 40px 20px;
    }
    .aboutNews h3 {
        font-size: 22px;
    }
    .aboutNews p {
        margin: 20px 0 30px;
        font-size: 15px;
    }
    .aboutNews h2 {
        font-size: 26px;
    }
    .newsForm {
        padding: 30px 20px;
        border-radius: 25px;
        gap: 25px;
    }
    .formInput {
        max-width: 100%;
    }

    .mainFooter {
        padding: 40px 20px 20px;
        grid-template-columns: 1fr;
        grid-template-areas:
            "logo"
            "body"
            "copyright";
        row-gap: 30px;
    }
    .footerBody {
        border-left: none;
        border-top: 4px solid rgba(255, 255, 255, 0.7);
        padding-left: 0;
        padding-top: 30px;
    }
    .footerColumns {
        grid-template-columns: 1fr;
        gap: 25px;
    }
    .footerCopyright {
        text-align: left;
        margin-top: 20px;
    }
}
```

---

## css/contacts.css

```css
@import url('https://fonts.googleapis.com/css2?family=Poppins:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap');

*{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body{
    font-family: "Poppins", sans-serif;
    width: 100%;
    overflow-x: hidden;
    background-color: #ffffff; 
}

.heroContent{
    width: 100%;            
    max-width: 1920px;     
    margin: 0 auto;        
    min-height: 100vh;
    background-color: #ffffff; 
    box-shadow: 0 0 20px rgba(0, 0, 0, 0.05);
}


header.homeHeader {
    width: 100%;
    display: flex;
    padding: 20px 60px;
    justify-content: space-between;
    align-items: center;
    background-color: #ffffff;
    box-shadow: 0 6px 15px rgba(0, 0, 0, 0.08);
    position: sticky;
    top: 0;
    z-index: 1000;
}

.homeHeaderImg {
    width: 110px;
    height: auto;
    object-fit: contain;
}

.homeHeaderNav ul {
    display: flex;
    align-items: center;
    list-style: none;
    gap: 35px;
}

.homeHeaderNav a {
    text-decoration: none;
    color: #3E4C35;
    font-size: 14px;
    font-weight: 600;
    transition: 0.2s;
    gap: 70px
}


.SimpleBtn:hover {
    transition: 0.5s;
    border-bottom: 2px solid #6BBF00 ;
    font-size: 16px;
}

.RegBtn {
    background-color: #3E4C35;
    color: white;
    padding: 10px 16px;
    border-radius: 20px;
    transition: 0.3s;
}

.RegBtn:hover {
    background-color: #C0FD75;
    color: #3E4C35;
}

.logoutBtnHeader {
    color: #666666;
    padding: 8px 14px;
    border-radius: 8px;
    transition: 0.3s;
}

.logoutBtnHeader:hover {
    background-color: #fef2f2;
    color: #ef4444 !important;
}

.vdb-hamburguer-btn {
    display: none;
    flex-direction: column;
    justify-content: space-between;
    width: 30px;
    height: 22px;
    background: transparent;
    border: none;
    cursor: pointer;
    z-index: 1001;
    padding: 0;
}

.vdb-hamburguer-btn span {
    width: 100%;
    height: 3px;
    background-color: #3E4C35;
    border-radius: 4px;
    transition: all 0.3s ease;
}


.vdb-menu-overlay {
    position: fixed;
    inset: 0;
    background: rgba(17, 29, 17, 0.5);
    backdrop-filter: blur(3px);
    z-index: 9998;
    opacity: 0;
    visibility: hidden;
    transition: opacity 0.3s ease, visibility 0.3s ease;
}

.vdb-menu-lateral {
    position: fixed;
    top: 0;
    right: -300px;
    width: 300px;
    height: 100vh;
    background: #ffffff;
    z-index: 9999;
    box-shadow: -5px 0 25px rgba(0,0,0,0.15);
    display: flex;
    flex-direction: column;
    padding: 24px;
    transition: right 0.35s cubic-bezier(0.4, 0, 0.2, 1);
}

.vdb-menu-lateral.is-ativo {
    right: 0;
}

.vdb-menu-overlay.is-ativo {
    opacity: 1;
    visibility: visible;
}

.vdb-menu-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 30px;
    border-bottom: 1px solid #e2e8df;
    padding-bottom: 15px;
}

.vdb-menu-header h3 {
    color: #3E4C35;
    font-size: 1.2rem;
    font-weight: 700;
}

.vdb-fechar-menu {
    background: none;
    border: none;
    font-size: 2rem;
    color: #3E4C35;
    cursor: pointer;
    line-height: 1;
}

.vdb-menu-links {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 16px;
}

.vdb-menu-links a {
    text-decoration: none;
    color: #3E4C35;
    font-size: 1.05rem;
    font-weight: 600;
    display: block;
    padding: 10px 12px;
    border-radius: 8px;
    transition: background 0.2s, color 0.2s;
}

.vdb-menu-links a:hover {
    background-color: #EEFFF0;
}

.vdb-menu-links .vdb-sair-link {
    color: #3E4C35;
    margin-top: 20px;
    border-top: 1px solid #e2e8df;
    padding-top: 20px;
}

.vdb-menu-links .vdb-sair-link:hover {
    color: #ef4444 !important;
    background-color: #fef2f2 !important; 
}

.heroServiceCentral{
    background-color: #ffffff;
    padding: 80px;
    width: 100%;
}

.heroServiceCentral h2{
    color: #3E4C35;
    font-size: 28px;
    font-weight: 700;
}
.heroServiceCentral p{
    font-size: 14px;
    margin-top: 6px;
    margin-bottom: 64px;
}

.heroServiceCards{
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    justify-content: center;
    gap: 30px;
    line-height: 1.1;
}


.heroServicesMapBox,
.heroServicesRequestBox,
.heroServicesNewsBox,
.heroServicesContactBox{
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    background-color: #fff;
    border: 1px solid rgba(0, 0, 0, 0.2);
    border-radius: 24px;
    padding: 35px;
    max-height: 230px;
    object-fit: contain;

}

.heroServicesMapBox:hover,
.heroServicesRequestBox:hover,
.heroServicesNewsBox:hover,
.heroServicesContactBox:hover{
    transition: 0.3s;
    transform: translateY(-4px);
    box-shadow: 0 10px 25px rgba(62, 76, 53, 0.12);
    color: #3E4C35;
}

.heroServicesMapBox a,
.heroServicesRequestBox a,
.heroServicesNewsBox a,
.heroServicesContactBox a{
    display: flex;
    line-height: 0.1;
    text-decoration: none;
    color: black;
    justify-content: flex-end;
}
.heroServicesMapBox a:hover,
.heroServicesRequestBox a:hover,
.heroServicesNewsBox a:hover,
.heroServicesContactBox a:hover{
    transition: 0.2s;
    padding: 0 20px;
    color: #3E4C35;
    font-weight: 700;
}

.heroServicesMapBox img,
.heroServicesRequestBox img,
.heroServicesNewsBox img,
.heroServicesContactBox img{
    height: 50px;
    width: 50px;
    background-color: #EEFFF0;
    border-radius: 5px;
    padding: 10px;
    margin-bottom: 10px;
}


.mainFooter {
    background:
        radial-gradient(ellipse 45% 70% at 50% 45%, #74cd0e 0%, rgba(116, 205, 14, 0) 100%),
        linear-gradient(90deg, #a4ee77 0%, #9bea62 100%);
    color: #ffffff;
    padding: 50px 80px 30px;
    display: grid;
    grid-template-columns: auto 1fr;
    grid-template-areas:
        "logo body"
        "logo copyright";
    column-gap: 40px;
    align-items: start;
    width: 100%;
    margin-top: 80px;
}


.footerLogoContainer {
    grid-area: logo;
    align-self: center;
}

.footerLogoImg {
    width: 150px;
    height: auto;
}


.footerBody {
    grid-area: body;
    border-left: 4px solid rgba(255, 255, 255, 0.7);
    padding-left: 40px;
}


.footerTagline {
    font-size: 22px;
    font-weight: 400;
    line-height: 1.3;
    max-width: 600px;
    margin-bottom: 40px;
    color: #ffffff;
}


.footerColumns {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 30px;
}

.footerColumn {
    display: flex;
    flex-direction: column;
    font-style: normal;
}


.footerColumn h4 {
    font-size: 11px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    line-height: 1.4;
    margin-bottom: 14px;
    color: #ffffff;
}


.footerColumn ul {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 10px;
}


.footerColumn a {
    font-size: 13px;
    font-weight: 400;
    color: #ffffff;
    text-decoration: none;
    transition: opacity 0.2s ease;
}

.footerColumn a:hover {
    opacity: 0.75;
}


.socialLinks {
    display: flex;
    gap: 12px;
    margin-top: 4px;
}

.socialLinks a {
    display: flex;
    align-items: center;
    justify-content: center;
    color: #ffffff;
}

.socialLinks svg {
    width: 24px;
    height: 24px;
}


.footerCopyright {
    grid-area: copyright;
    font-size: 11px;
    font-weight: 400;
    color: rgba(255, 255, 255, 0.9);
    text-align: right;
    margin-top: 40px;
}

@media (max-width: 1024px) {
    header.heroHeader {
        padding: 20px 40px;
    }
    .heroHeaderNav ul {
        gap: 30px;
    }
    .heroServiceCentral {
        padding: 60px 40px;
    }
    .footerColumns {
        grid-template-columns: repeat(2, 1fr);
        gap: 25px;
    }
}

@media (max-width: 768px) {
    header.heroHeader {
        padding: 15px 20px;
        flex-direction: column;
        gap: 15px;
    }
    .heroHeaderNav ul {
        gap: 15px;
        flex-wrap: wrap;
        justify-content: center;
    }
    .heroServiceCentral {
        padding: 40px 20px;
    }
    .heroServiceCards {
        grid-template-columns: 1fr; 
    }
    .mainFooter {
        padding: 40px 20px 20px;
        grid-template-columns: 1fr;
        grid-template-areas:
            "logo"
            "body"
            "copyright";
        row-gap: 30px;
    }
    .footerBody {
        border-left: none;
        border-top: 4px solid rgba(255, 255, 255, 0.7);
        padding-left: 0;
        padding-top: 30px;
    }
    .footerColumns {
        grid-template-columns: 1fr;
        gap: 25px;
    }
    .footerCopyright {
        text-align: left;
        margin-top: 20px;
    }
}
```

---

## css/login.css

```css
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap');

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Poppins', sans-serif;
}

body {
    height: 100dvh;
    display: flex;
    justify-content: center;
    align-items: center;
    overflow: hidden;
    background: url('../assets/img/login\ fundo.png') no-repeat center center / cover;
}

.heroContent {
    width: 100%;
    height: 100%;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 16px;
    overflow: hidden;
}

.container {
    width: 370px;
    max-width: 100%;
    background-color: rgba(0, 0, 0, 0.25);
    border: 2px solid rgba(255, 255, 255, 0.2);
    border-radius: 10px;
    color: white;
    padding: 22px 28px;
    box-shadow: 0 0 10px rgba(0, 0, 0, 0.2);
    backdrop-filter: blur(10px);
}

.container h1 {
    font-size: 28px;
    text-align: center;
}

.login-feedback {
    min-height: 16px;
    margin-top: 6px;
    font-size: 12.5px;
    text-align: center;
    color: #ffd6d6;
}

.login-feedback.sucesso {
    color: #c0fd75;
}

.input-box {
    position: relative;
    width: 100%;
    height: 42px;
    margin: 15px 0;
}

.input-box input {
    width: 100%;
    height: 100%;
    background-color: transparent;
    border: 2px solid rgba(255, 255, 255, 0.2);
    border-radius: 40px;
    outline: none;
    font-size: 14px;
    color: white;
    padding: 0 40px 0 16px;
    transition: border-color 0.25s ease;
}

.input-box input::placeholder {
    color: rgba(255, 255, 255, 0.85);
}

.input-box.erro input {
    border-color: #ff6b6b;
}

.input-box i {
    position: absolute;
    right: 16px;
    top: 50%;
    transform: translateY(-50%);
    font-size: 18px;
}

#toggleSenha {
    cursor: pointer;
}

.remember-forgot {
    display: flex;
    justify-content: space-between;
    font-size: 12.5px;
    margin: -2px 0 10px;
}

.remember-forgot label input {
    accent-color: #fff;
    margin-right: 5px;
}

.remember-forgot a {
    text-decoration: none;
    color: #fff;
}

.remember-forgot a:hover {
    text-decoration: underline;
}

.login {
    width: 100%;
    height: 42px;
    background-color: #fff;
    border: none;
    border-radius: 40px;
    cursor: pointer;
    font-size: 14px;
    color: #333;
    font-weight: 600;
    box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
    transition: 0.3s;
    margin-top: 8px;
}

.login:hover {
    background-color: #6BBF00;
    color: #fffffe;
    transform: translateY(-2px);
    box-shadow: 0 6px 16px rgba(0, 0, 0, 0.25);
}

.register-link {
    font-size: 12.5px;
    text-align: center;
    margin: 12px 0 2px;
}

.register-link a {
    text-decoration: none;
    color: #fff;
    font-weight: 600;
}

.register-link a:hover {
    text-decoration: underline;
}

@media (max-width: 600px) {
    .heroContent {
        padding: 12px;
    }

    .container {
        width: 340px;
        padding: 18px 20px;
    }

    .container h1 {
        font-size: 24px;
    }

    .input-box {
        height: 40px;
        margin: 12px 0;
    }

    .input-box input {
        font-size: 13.5px;
        padding: 0 36px 0 14px;
    }

    .login {
        height: 40px;
        font-size: 13.5px;
        margin-top: 6px;
    }
}
```

---

## css/registrar-se.css

```css
@import url('https://fonts.googleapis.com/css2?family=Poppins:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap');


* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: "Poppins";
}

body {
    min-height: 100vh;
    background: url(../assets/img/REGISTRE-SE\ fundo.png);
}


.homeContent {
    min-height: 100vh;
    width: 100%;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 40px 20px;
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
}

.containerregistrar-se {
    width: 100%;
    max-width: 650px;
     background-color: rgba(0, 0, 0, 0.25);
     border-radius: 20px;
      box-shadow: 0 0 10px rgba(0, 0, 0, 0.2);
}

.secçãoregistrar-se {
    width: 100%;
    padding: 35px 40px;
    background: rgba(255, 255, 255, 0.20);
    backdrop-filter: blur(15px);
    -webkit-backdrop-filter: blur(15px);
    border: 1px solid rgba(255, 255, 255, 0.35);
    border-radius: 20px;
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.12);
}

.registrar-se {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 10px;
}

.registrar-se h1 {
    font-size: 32px;
    color: #293b20;
}

.registrar-se p {
    font-size: 13px;
}

.registrar-se a {
    color: #526d25;
    font-weight: bold;
    text-decoration: none;
}

.prgfregistro {
    margin: 12px 0 25px;
    font-size: 13px;
    color: #454545;
}

.informaçõespessoaisregistrar-se,
.informaçõesdecontato-registrar-se,
.segurançaregistrar-se {
    display: flex;
    align-items: center;
    gap: 12px;
    margin: 15px 0 20px;
}

.informaçõespessoaisregistrar-se img,
.informaçõesdecontato-registrar-se img,
.segurançaregistrar-se img {
    width: 25px;
    height: 25px;
    object-fit: contain;
}

.informaçõespessoaisregistrar-se h2,
.informaçõesdecontato-registrar-se h2,
.segurançaregistrar-se h2 {
    font-size: 16px;
    color: #35452a;
}


.informaçõesregistrar {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 15px;
}

.cpfregistrar-se,
.cepregistrar-se {
    grid-column: 1 / -1;
}
form h4 {
    font-size: 13px;
    font-weight: 600;
    color: #303030;
    margin-top: 10px;
}

form input:not([type="checkbox"]) {
    width: 100%;
    height: 40px;
    padding: 0 12px;
    background: rgba(255, 255, 255, 0.85);
    border: 1px solid rgba(255, 255, 255, 0.7);
    border-radius: 7px;
    outline: none;
    font-size: 13px;
    color: #333;
    transition: 0.3s;
}

form input:focus {
    border-color: #91a82e;
    box-shadow: 0 0 5px rgba(145, 168, 46, 0.4);
}

.datadenascimentoregistrar-se,
.telefoneregistrar-se,
.senharegistrar-se,
.cofirmarsenha-registrar-se {
    position: relative;
}

.datadenascimentoregistrar-se i,
.telefoneregistrar-se i,
.cofirmarsenha-registrar-se i {
    position: absolute;
    left: 12px;
    bottom: 10px;
    font-size: 17px;
    color: #68745c;
}

.senharegistrar-se i{
     position: absolute;
    left: 12px;
    bottom: 27px;
    font-size: 17px;
    color: #68745c;
}

.datadenascimentoregistrar-se input,
.telefoneregistrar-se input,
.senharegistrar-se input,
.cofirmarsenha-registrar-se input {
    padding-left: 38px !important;
}

.senharegistrar-se p {
    font-size: 10px;
    color: #454545;
    margin-top: 5px;
}


form hr {
    border: none;
    border-top: 1px solid rgba(255, 255, 255, 0.55);
    margin: 22px 0;
}


.input-checbox {
    display: flex;
    align-items: flex-start;
    gap: 8px;

    margin: 20px 0;
}

.input-checbox input[type="checkbox"] {
    margin-top: 3px;
}

.input-checbox label {
    font-size: 12px;
    color: #333;
    line-height: 1.5;
}

.input-checbox a {
    font-weight: bold;
    text-decoration: none;
}


.criarcontaregistrar-se {
    width: 100%;
    height: 45px;
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 10px;
    background-color: #AFFF3E;
    color: #35451d;
    border: none;
    border-radius: 8px;
    font-size: 15px;
    font-weight: bold;
    cursor: pointer;
    transition: 0.3s;
}

.criarcontaregistrar-se:hover {
    background-color: #AFFF3E;
    transform: translateY(-2px);
}

.criarcontaregistrar-se i {
    font-size: 19px;
}

body.modal-ativo .container,
body.modal-ativo .heroContent,
body.modal-ativo main {
  filter: blur(5px);
  pointer-events: none;
  transition: filter 0.3s ease;
}


.modal-sucesso-overlay[hidden] {
  display: none !important;
}


.modal-sucesso-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.45);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 9999;
}


.modal-sucesso-box {
  background-color: #ffffff;
  padding: 32px 36px;
  border-radius: 16px;
  text-align: center;
  box-shadow: 0 12px 30px rgba(0, 0, 0, 0.25);
  max-width: 400px;
  width: 90%;
  animation: aparecerCartao 0.3s ease-out;
}

.modal-sucesso-box h3 {
  color: #3E4C35;
  margin-bottom: 10px;
  font-size: 22px;
}

.modal-sucesso-box p {
  color: #555555;
  margin-bottom: 24px;
  font-size: 15px;
  line-height: 1.5;
}

.modal-sucesso-btn {
  background-color: #3E4C35;
  color: #ffffff;
  border: none;
  padding: 12px 24px;
  border-radius: 8px;
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  width: 100%;
  transition: background-color 0.2s ease, color 0.2s ease;
}

.modal-sucesso-btn:hover {
  background-color: #6BBF00;
  color: #3E4C35;
}

@keyframes aparecerCartao {
  from {
    transform: scale(0.85);
    opacity: 0;
  }
  to {
    transform: scale(1);
    opacity: 1;
  }
}

@media (max-width: 600px) {

    .secçãoregistrar-se {
        padding: 25px 20px;
    }

    .registrar-se h1 {
        font-size: 26px;
    }

    .informaçõesregistrar {
        grid-template-columns: 1fr;
    }

    .cpfregistrar-se {
        grid-column: auto;
    }
}


```

---

## css/esqueci-senha.css

```css
.subtitulo-recuperar {
    margin-top: 10px;
    font-size: 13px;
    line-height: 1.45;
    text-align: center;
    color: rgba(255, 255, 255, 0.88);
}

#recuperarForm .input-box {
    margin: 24px 0 18px;
}

#recuperarForm .login {
    margin-top: 8px;
}

@media (max-width: 600px) {
    .subtitulo-recuperar {
        font-size: 12.5px;
    }
}
```

---

## css/ocorrencias-na-regiao.css

```css
@import url('https://fonts.googleapis.com/css2?family=Poppins:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Poppins', sans-serif;
  width: 100%;
  overflow-x: hidden;
  background-color: #ffffff;
}

.heroContent {
  width: 100%;
  max-width: 1920px;
  margin: 0 auto;
  min-height: 100vh;
  background-color: #ffffff;
  box-shadow: 0 0 20px rgba(0, 0, 0, 0.05);
}

header.homeHeader {
    width: 100%;
    display: flex;
    padding: 20px 60px;
    justify-content: space-between;
    align-items: center;
    background-color: #ffffff;
    box-shadow: 0 6px 15px rgba(0, 0, 0, 0.08);
    position: sticky;
    top: 0;
    z-index: 1000;
}

.homeHeaderImg {
    width: 110px;
    height: auto;
    object-fit: contain;
}

.homeHeaderNav ul {
    display: flex;
    align-items: center;
    list-style: none;
    gap: 35px;
}

.homeHeaderNav a {
    text-decoration: none;
    color: #3E4C35;
    font-size: 14px;
    font-weight: 600;
    transition: 0.2s;
    gap: 70px
}


.SimpleBtn:hover {
    transition: 0.5s;
    border-bottom: 2px solid #6BBF00 ;
    font-size: 16px;
}

.RegBtn {
    background-color: #3E4C35;
    color: white;
    padding: 10px 16px;
    border-radius: 20px;
    transition: 0.3s;
}

.RegBtn:hover {
    background-color: #C0FD75;
    color: #3E4C35;
}

.logoutBtnHeader {
    color: #666666;
    padding: 8px 14px;
    border-radius: 8px;
    transition: 0.3s;
}

.logoutBtnHeader:hover {
    background-color: #fef2f2;
    color: #ef4444 !important;
}

.vdb-hamburguer-btn {
    display: none;
    flex-direction: column;
    justify-content: space-between;
    width: 30px;
    height: 22px;
    background: transparent;
    border: none;
    cursor: pointer;
    z-index: 1001;
    padding: 0;
}

.vdb-hamburguer-btn span {
    width: 100%;
    height: 3px;
    background-color: #3E4C35;
    border-radius: 4px;
    transition: all 0.3s ease;
}

.vdb-menu-overlay {
    position: fixed;
    inset: 0;
    background: rgba(17, 29, 17, 0.5);
    backdrop-filter: blur(3px);
    z-index: 9998;
    opacity: 0;
    visibility: hidden;
    transition: opacity 0.3s ease, visibility 0.3s ease;
}

.vdb-menu-lateral {
    position: fixed;
    top: 0;
    right: -300px;
    width: 300px;
    height: 100vh;
    background: #ffffff;
    z-index: 9999;
    box-shadow: -5px 0 25px rgba(0,0,0,0.15);
    display: flex;
    flex-direction: column;
    padding: 24px;
    transition: right 0.35s cubic-bezier(0.4, 0, 0.2, 1);
}

.vdb-menu-lateral.is-ativo {
    right: 0;
}

.vdb-menu-overlay.is-ativo {
    opacity: 1;
    visibility: visible;
}

.vdb-menu-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 30px;
    border-bottom: 1px solid #e2e8df;
    padding-bottom: 15px;
}

.vdb-menu-header h3 {
    color: #3E4C35;
    font-size: 1.2rem;
    font-weight: 700;
}

.vdb-fechar-menu {
    background: none;
    border: none;
    font-size: 2rem;
    color: #3E4C35;
    cursor: pointer;
    line-height: 1;
}

.vdb-menu-links {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 16px;
}

.vdb-menu-links a {
    text-decoration: none;
    color: #3E4C35;
    font-size: 1.05rem;
    font-weight: 600;
    display: block;
    padding: 10px 12px;
    border-radius: 8px;
    transition: background 0.2s, color 0.2s;
}

.vdb-menu-links a:hover {
    background-color: #EEFFF0;
}


.vdb-menu-links .vdb-sair-link {
    color: #3E4C35;
    margin-top: 20px;
    border-top: 1px solid #e2e8df;
    padding-top: 20px;
}

.vdb-menu-links .vdb-sair-link:hover {
    color: #ef4444 !important;
    background-color: #fef2f2 !important; 
}

@media (max-width: 1070px) {
    .homeHeaderNav {
        display: none !important;
    }
    .vdb-hamburguer-btn {
        display: flex !important; 
    }
    header.homeHeader {
        padding: 16px 24px;
    }
}


.regiaoContainer {
  width: 100%;
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 80px;
}

.regiaoTopo {
  background-color: #ecfaeb;
  padding: 50px 0 60px;
}

.regiaoTextos {
  margin-bottom: 28px;
}

.regiaoTitulo {
  font-size: 32px;
  font-weight: 700;
  color: #3e4c35;
  margin-bottom: 8px;
}

.regiaoSubtitulo {
  font-size: 16px;
  font-weight: 400;
  color: #3e4c35;
  line-height: 1.5;
  max-width: 620px;
  margin-bottom: 10px;
}

.regiaoDestaque {
  font-size: 15px;
  font-weight: 700;
  color: #6bbf00;
}

.regiaoMapaBox {
  position: relative;
  width: 100%;
  height: 400px;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.08);
  background-color: #dfe8de;
}

.regiaoMapaImg {
  width: 100%;
  height: 470px;
  margin-top: -65px;
  border: none;
  display: block;
}

.regiaoBarraPesquisa {
  position: absolute;
  top: 20px;
  left: 50%;
  transform: translateX(-50%);
  width: 82%;
  max-width: 820px;
  background-color: rgba(235, 235, 235, 0.94);
  border-radius: 30px;
  padding: 12px 24px;
  display: flex;
  align-items: center;
  gap: 12px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.12);
  z-index: 2;
}

.regiaoLupa {
  font-size: 16px;
  color: #4a5544;
  cursor: pointer;
}

.regiaoBarraPesquisa input {
  width: 100%;
  border: none;
  background: transparent;
  font-family: 'Poppins', sans-serif;
  font-size: 15px;
  font-weight: 500;
  color: #3e4c35;
  outline: none;
}

.regiaoBarraPesquisa input::placeholder {
  color: #5c6656;
}

.regiaoBtnNova {
  position: absolute;
  bottom: 22px;
  right: 28px;
  background-color: #c0fd75;
  color: #3e4c35;
  font-size: 16px;
  font-weight: 700;
  text-decoration: none;
  padding: 12px 26px;
  border-radius: 30px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.18);
  transition: 0.2s;
  z-index: 2;
}

.regiaoBtnNova:hover {
  background-color: #6bbf00;
  color: #ffffff;
}

.regiaoOcorrencias {
  padding: 36px 0 20px;
  background-color: #ffffff;
}

.regiaoFiltros {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 22px;
  margin-bottom: 36px;
}

.regiaoFiltroTitulo {
  font-size: 17px;
  font-weight: 700;
  color: #6bbf00;
}

.regiaoFiltroCategorias,
.regiaoFiltroStatus {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 18px;
}

.filtroBtn,
.filtroStatusBtn {
  background: none;
  border: none;
  font-family: 'Poppins', sans-serif;
  font-size: 14px;
  font-weight: 500;
  color: #3e4c35;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 7px;
  padding: 4px 8px;
  border-radius: 16px;
}

.filtroBtn.selecionado,
.filtroStatusBtn.selecionado,
.filtroBtn:hover,
.filtroStatusBtn:hover {
  font-weight: 700;
  background-color: #ecfaeb;
}

.regiaoDivisor {
  width: 2px;
  height: 22px;
  background-color: #a3a3a3;
}

.bolinhaStatus {
  width: 11px;
  height: 11px;
  border-radius: 50%;
  display: inline-block;
}

.bolinhaAberta {
  background-color: #f01e1e;
}

.bolinhaAndamento {
  background-color: #f5820d;
}

.bolinhaResolvida {
  background-color: #28a745;
}

.regiaoGridCards {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 28px 48px;
}

.cardOcorrencia {
  background-color: #c0fd75;
  border-radius: 14px;
  padding: 16px 20px 14px;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.14);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 12px;
  transition: 0.2s;
}

.cardOcorrencia:hover {
  transform: translateY(-3px);
}

.cardTopo {
  display: flex;
  align-items: center;
  gap: 18px;
}

.cardFoto {
  width: 115px;
  height: 85px;
  border-radius: 10px;
  object-fit: cover;
  background-color: #8bb567;
}

.cardDados {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.cardDados h3 {
  font-size: 16px;
  font-weight: 700;
  color: #3e4c35;
  line-height: 1.25;
}

.cardEndereco {
  font-size: 14px;
  font-weight: 400;
  color: #3e4c35;
  margin-bottom: 4px;
}

.cardStatus {
  display: block;
  width: 100%;
  text-align: center;
  color: #ffffff;
  font-size: 13px;
  font-weight: 700;
  padding: 4px 14px;
  border-radius: 20px;
}

.statusAberto {
  background-color: #f01e1e;
}

.statusAndamento {
  background-color: #f5820d;
}

.statusResolvido {
  background-color: #38b000;
}

.cardAcoes {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 4px 8px 0;
}

.cardBtnAcao {
  background: none;
  border: none;
  font-family: 'Poppins', sans-serif;
  font-size: 13px;
  font-weight: 700;
  color: #3e4c35;
  display: inline-flex;
  align-items: center;
  gap: 6px;
  cursor: pointer;
}

.cardBtnAcao span {
  font-size: 15px;
}

.cardBtnAcao.apoiado .iconeCoracao {
  color: #f01e1e;
}

.cardBtnAcao:hover {
  opacity: 0.75;
}

.modalOverlay {
  display: none;
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  justify-content: center;
  align-items: center;
  z-index: 50;
  padding: 20px;
}

.modalOverlay.aberto {
  display: flex;
}

.modalCaixa {
  background-color: #ffffff;
  width: 100%;
  max-width: 480px;
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
}

.modalTopo {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
  border-bottom: 1px solid #e5ece4;
  padding-bottom: 10px;
}

.modalTopo h3 {
  font-size: 17px;
  color: #3e4c35;
}

.modalFechar {
  background: none;
  border: none;
  font-size: 18px;
  font-weight: 700;
  color: #3e4c35;
  cursor: pointer;
}

.listaComentarios {
  display: flex;
  flex-direction: column;
  gap: 10px;
  max-height: 220px;
  overflow-y: auto;
  margin-bottom: 16px;
}

.comentarioItem {
  background-color: #ecfaeb;
  padding: 10px 14px;
  border-radius: 10px;
  font-size: 13px;
  color: #3e4c35;
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.formComentario {
  display: flex;
  gap: 8px;
}

.formComentario input {
  flex: 1;
  padding: 10px 14px;
  border: 1px solid #c5d4c2;
  border-radius: 20px;
  font-family: 'Poppins', sans-serif;
  font-size: 13px;
  outline: none;
}

.formComentario button {
  background-color: #3e4c35;
  color: #ffffff;
  border: none;
  border-radius: 20px;
  padding: 10px 18px;
  font-family: 'Poppins', sans-serif;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
}

.formComentario button:hover {
  background-color: #6bbf00;
}

.toastMensagem {
  position: fixed;
  bottom: 24px;
  left: 50%;
  transform: translateX(-50%);
  background-color: #3e4c35;
  color: #ffffff;
  padding: 12px 24px;
  border-radius: 30px;
  font-size: 14px;
  font-weight: 600;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.22);
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.3s ease;
  z-index: 60;
}

.toastMensagem.visivel {
  opacity: 1;
}

.mainFooter {
  background:
    radial-gradient(
      ellipse 45% 70% at 50% 45%,
      #74cd0e 0%,
      rgba(116, 205, 14, 0) 100%
    ),
    linear-gradient(90deg, #a4ee77 0%, #9bea62 100%);
  color: #ffffff;
  padding: 50px 80px 30px;
  display: grid;
  grid-template-columns: auto 1fr;
  grid-template-areas:
    'logo body'
    'logo copyright';
  column-gap: 40px;
  align-items: start;
  width: 100%;
  margin-top: 80px;
}

.footerLogoContainer {
  grid-area: logo;
  align-self: center;
}

.footerLogoImg {
  width: 150px;
  height: auto;
}

.footerBody {
  grid-area: body;
  border-left: 4px solid rgba(255, 255, 255, 0.7);
  padding-left: 40px;
}

.footerTagline {
  font-size: 22px;
  font-weight: 400;
  line-height: 1.3;
  max-width: 600px;
  margin-bottom: 40px;
  color: #ffffff;
}

.footerColumns {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 30px;
}

.footerColumn {
  display: flex;
  flex-direction: column;
  font-style: normal;
}

.footerColumn h4 {
  font-size: 11px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  line-height: 1.4;
  margin-bottom: 14px;
  color: #ffffff;
}

.footerColumn ul {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.footerColumn a {
  font-size: 13px;
  font-weight: 400;
  color: #ffffff;
  text-decoration: none;
  transition: opacity 0.2s ease;
}

.footerColumn a:hover {
  opacity: 0.75;
}

.socialLinks {
  display: flex;
  gap: 12px;
  margin-top: 4px;
}

.socialLinks a {
  display: flex;
  align-items: center;
  justify-content: center;
  color: #ffffff;
}

.socialLinks svg {
  width: 24px;
  height: 24px;
}

.footerCopyright {
  grid-area: copyright;
  font-size: 11px;
  font-weight: 400;
  color: rgba(255, 255, 255, 0.9);
  text-align: right;
  margin-top: 40px;
}

@media (max-width: 1150px) {
  header.heroHeader,
  header {
    padding: 20px 32px;
  }

  .heroHeaderNav,
  .heroHeaderNav ul {
    gap: 28px;
  }

  .regiaoContainer {
    padding: 0 32px;
  }

  .regiaoGridCards {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 768px) {
  header.heroHeader,
  header {
    flex-direction: column;
    gap: 16px;
  }

  .heroHeaderNav ul {
    flex-wrap: wrap;
    justify-content: center;
    gap: 16px;
  }

  .regiaoMapaBox {
    height: 320px;
  }

  .regiaoBarraPesquisa {
    width: 92%;
    padding: 10px 16px;
  }

  .regiaoBtnNova {
    font-size: 14px;
    padding: 10px 20px;
    right: 16px;
    bottom: 16px;
  }

  .mainFooter {
    grid-template-columns: 1fr;
    grid-template-areas:
      'logo'
      'body'
      'copyright';
    padding: 40px 32px 24px;
    gap: 24px;
  }

  .footerBody {
    border-left: none;
    padding-left: 0;
  }

  .footerColumns {
    grid-template-columns: repeat(2, 1fr);
  }
}

```

---

## css/novas-ocorrencias.css

```css
header.homeHeader {
    width: 100%;
    display: flex;
    padding: 20px 60px;
    justify-content: space-between;
    align-items: center;
    background-color: #ffffff;
    box-shadow: 0 6px 15px rgba(0, 0, 0, 0.08);
    position: sticky;
    top: 0;
    z-index: 1000;
}

.homeHeaderImg {
    width: 110px;
    height: auto;
    object-fit: contain;
}

.homeHeaderNav ul {
    display: flex;
    align-items: center;
    list-style: none;
    gap: 35px;
}

.homeHeaderNav a {
    text-decoration: none;
    color: #3E4C35;
    font-size: 14px;
    font-weight: 600;
    transition: 0.2s;
    gap: 70px
}


.SimpleBtn:hover {
    transition: 0.5s;
    border-bottom: 2px solid #6BBF00 ;
    font-size: 16px;
}

.RegBtn {
    background-color: #3E4C35;
    color: white;
    padding: 10px 16px;
    border-radius: 20px;
    transition: 0.3s;
}

.RegBtn:hover {
    background-color: #C0FD75;
    color: #3E4C35;
}

.logoutBtnHeader {
    color: #666666;
    padding: 8px 14px;
    border-radius: 8px;
    transition: 0.3s;
}

.logoutBtnHeader:hover {
    background-color: #fef2f2;
    color: #ef4444 !important;
}

.vdb-hamburguer-btn {
    display: none;
    flex-direction: column;
    justify-content: space-between;
    width: 30px;
    height: 22px;
    background: transparent;
    border: none;
    cursor: pointer;
    z-index: 1001;
    padding: 0;
}

.vdb-hamburguer-btn span {
    width: 100%;
    height: 3px;
    background-color: #3E4C35;
    border-radius: 4px;
    transition: all 0.3s ease;
}

.vdb-menu-overlay {
    position: fixed;
    inset: 0;
    background: rgba(17, 29, 17, 0.5);
    backdrop-filter: blur(3px);
    z-index: 9998;
    opacity: 0;
    visibility: hidden;
    transition: opacity 0.3s ease, visibility 0.3s ease;
}

.vdb-menu-lateral {
    position: fixed;
    top: 0;
    right: -300px;
    width: 300px;
    height: 100vh;
    background: #ffffff;
    z-index: 9999;
    box-shadow: -5px 0 25px rgba(0,0,0,0.15);
    display: flex;
    flex-direction: column;
    padding: 24px;
    transition: right 0.35s cubic-bezier(0.4, 0, 0.2, 1);
}

.vdb-menu-lateral.is-ativo {
    right: 0;
}

.vdb-menu-overlay.is-ativo {
    opacity: 1;
    visibility: visible;
}

.vdb-menu-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 30px;
    border-bottom: 1px solid #e2e8df;
    padding-bottom: 15px;
}

.vdb-menu-header h3 {
    color: #3E4C35;
    font-size: 1.2rem;
    font-weight: 700;
}

.vdb-fechar-menu {
    background: none;
    border: none;
    font-size: 2rem;
    color: #3E4C35;
    cursor: pointer;
    line-height: 1;
}

.vdb-menu-links {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 16px;
}

.vdb-menu-links a {
    text-decoration: none;
    color: #3E4C35;
    font-size: 1.05rem;
    font-weight: 600;
    display: block;
    padding: 10px 12px;
    border-radius: 8px;
    transition: background 0.2s, color 0.2s;
}

.vdb-menu-links a:hover {
    background-color: #EEFFF0;
}

.vdb-menu-links .vdb-sair-link {
    color: #3E4C35;
    margin-top: 20px;
    border-top: 1px solid #e2e8df;
    padding-top: 20px;
}

.vdb-menu-links .vdb-sair-link:hover {
    color: #ef4444 !important;
    background-color: #fef2f2 !important;
}

@media (max-width: 1070px) {
    .homeHeaderNav {
        display: none !important; 
    }
    .vdb-hamburguer-btn {
        display: flex !important; 
    }
    header.homeHeader {
        padding: 16px 24px;
    }
}


.ocorrenciaCartao {
  padding: 28px;
  border: 1px solid #dbe3d8;
  border-radius: 16px;
  background-color: #fff;
}

.novaOcorrencia {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 16px;
}

.ocorrenciaTextoAlerta {
  font-size: 13px;
  font-weight: 600;
}

.ocorrenciaNumero {
  font-size: 18px;
}

.rascunho {
  padding: 6px 16px;
  border: 1px solid var(--verdeBorda);
  border-radius: 999px;
  background-color: var(--verdeCard);
  font-size: 13px;
  font-weight: 600;
  color: var(--verdeEscuro);
}

.rascunho.enviada {
  background-color: var(--verdeVivo);
  border-color: var(--verdeVivo);
}

.ocorrenciaCartao > hr {
  margin: 20px 0;
}

#formOcorrencia {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

#formOcorrencia label,
#formOcorrencia legend {
  display: block;
  margin-bottom: 8px;
  font-size: 14px;
  font-weight: 600;
}

#formOcorrencia legend {
  padding: 0;
}

#formOcorrencia input[type="text"],
#formOcorrencia textarea {
  width: 100%;
  padding: 12px 16px;
  border: 1.5px solid var(--cinzaBorda);
  border-radius: 8px;
  background-color: #fff;
  font-size: 15px;
}

#formOcorrencia input::placeholder,
#formOcorrencia textarea::placeholder {
  color: #767676;
}

#formOcorrencia textarea {
  min-height: 130px;
  resize: vertical;
}

#formOcorrencia [aria-invalid="true"] {
  border-color: #b3261e;
}

.erroCampo {
  margin-top: 6px;
  font-size: 13px;
  font-weight: 500;
  color: #b3261e;
}

.categoriaOcorrencias fieldset,
.urgenciaOcorrencia fieldset {
  position: relative;
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.categoriaOcorrencias legend,
.urgenciaOcorrencia legend {
  width: 100%;
}

.categoriaOcorrencias input,
.urgenciaOcorrencia input {
  position: absolute;
  opacity: 0;
  width: 1px;
  height: 1px;
}

.categoriaOcorrencias label,
.urgenciaOcorrencia label {
  margin: 0 !important;
  padding: 8px 20px;
  border: 1.5px solid var(--cinzaBorda);
  border-radius: 999px;
  background-color: #fff;
  font-weight: 400 !important;
  cursor: pointer;
}

.categoriaOcorrencias label:hover,
.urgenciaOcorrencia label:hover {
  border-color: var(--verdeEscuro);
}

.categoriaOcorrencias input:checked + label,
.urgenciaOcorrencia input:checked + label {
  border-color: var(--verdeVivo);
  background-color: var(--verdeVivo);
  font-weight: 500 !important;
  color: var(--verdeEscuro);
}

.categoriaOcorrencias input:checked + label::before,
.urgenciaOcorrencia input:checked + label::before {
  content: "✓ ";
}

.categoriaOcorrencias input:focus-visible + label,
.urgenciaOcorrencia input:focus-visible + label {
  outline: 3px solid var(--verdeEscuro);
  outline-offset: 2px;
}

.localizacaoOcorrencia fieldset {
  display: grid;
  grid-template-columns: 1.6fr 1fr;
  grid-template-areas:
    "titulo titulo"
    "rotuloRua rotuloBairro"
    "campoRua campoBairro"
    "botao botao";
  column-gap: 16px;
}

.localizacaoOcorrencia legend {
  grid-area: titulo;
}

.localizacaoOcorrencia label[for="ruaEnumero"] {
  grid-area: rotuloRua;
}

.localizacaoOcorrencia label[for="bairro"] {
  grid-area: rotuloBairro;
}

#ruaEnumero {
  grid-area: campoRua;
}

#bairro {
  grid-area: campoBairro;
}

.minhaLocalizacao {
  grid-area: botao;
  justify-self: start;
  margin-top: 12px;
  padding: 8px 20px;
  border: 1.5px solid var(--verdeEscuro);
  border-radius: 999px;
  background-color: #fff;
  font-size: 14px;
  font-weight: 600;
}

.minhaLocalizacao:hover {
  background-color: var(--verdeCard);
}

#formOcorrencia hr {
  margin: 0;
}

.fotosOcorrencia fieldset {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}

.fotosOcorrencia legend {
  grid-column: 1 / -1;
}

.fotosOcorrencia legend span {
  font-weight: 400;
}

.fotosOcorrencia input {
  position: absolute;
  opacity: 0;
  width: 1px;
  height: 1px;
}

#formOcorrencia .fotosOcorrencia label {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 6px;
  min-height: 104px;
  margin: 0 !important;
  border: 2px dashed #5a7d4a;
  border-radius: 12px;
  background-color: #e8f4d8;
  cursor: pointer;
}

#formOcorrencia .fotosOcorrencia label::before {
  content: "";
  width: 22px;
  height: 22px;
  background-color: var(--verdeEscuro);
  mask: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='black' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='M3 8h4l2-3h6l2 3h4v12H3z'/%3E%3Ccircle cx='12' cy='13' r='4'/%3E%3C/svg%3E")
    center / contain no-repeat;
}

.fotosOcorrencia input:focus-visible + label {
  outline: 3px solid var(--verdeEscuro);
  outline-offset: 2px;
}

.semFotos {
  display: grid;
  place-items: center;
  min-height: 104px;
  padding: 12px;
  border: 2px solid var(--verdeEscuro);
  border-radius: 12px;
  text-align: center;
  font-size: 14px;
  font-weight: 600;
  color: #b3401a;
}

.semFotos.comFotos {
  color: var(--verdeEscuro);
}

.bts {
  display: flex;
  justify-content: flex-end;
  flex-wrap: wrap;
  gap: 16px;
}

.bts button {
  padding: 12px 28px;
  border: 2px solid var(--verdeEscuro);
  border-radius: 999px;
  font-size: 15px;
  font-weight: 600;
}

.salvar {
  background-color: #fff;
  color: var(--verdeEscuro);
}

.salvar:hover {
  background-color: var(--verdeCard);
}

.enviar {
  background-color: var(--verdeEscuro);
  color: #fff;
}

.enviar:hover {
  background-color: var(--verdeTitulo);
}

.depoisDeEnviarOcorrencia h2 {
  font-size: 20px;
}

.depoisDeEnviarOcorrencia ol {
  display: flex;
  flex-direction: column;
}

.depoisDeEnviarOcorrencia li {
  position: relative;
  padding: 0 0 16px 28px;
}

.depoisDeEnviarOcorrencia li::before {
  content: "";
  position: absolute;
  left: 0;
  top: 5px;
  z-index: 1;
  width: 14px;
  height: 14px;
  border: 3px solid var(--verdeVivo);
  border-radius: 50%;
  background-color: var(--verdeCard);
}

.depoisDeEnviarOcorrencia li:first-child::before {
  background-color: #4f9a1a;
  border-color: #4f9a1a;
}

.depoisDeEnviarOcorrencia li:not(:last-child)::after {
  content: "";
  position: absolute;
  left: 6px;
  top: 12px;
  bottom: -4px;
  width: 2px;
  background-color: #4f9a1a;
}

.depoisDeEnviarOcorrencia li strong {
  font-size: 15px;
  color: var(--verdeTitulo);
}

@media (max-width: 600px) {
  .fotosOcorrencia fieldset,
  .localizacaoOcorrencia fieldset {
    grid-template-columns: 1fr;
    grid-template-areas:
      "titulo"
      "rotuloRua"
      "campoRua"
      "rotuloBairro"
      "campoBairro"
      "botao";
  }

  .ocorrenciaCartao {
    padding: 20px;
  }
}

```

---

## css/acompanhamento.css

```css
:root {
    --verde-escuro: #2f4a2c;
    --verde-medio: #5f9e2a;
    --verde-claro: #edfbe9;
    --verde-tag: #dcf6d3;
    --verde-aviso: #b5dfa8;
    --lima: #a6f23a;
    --salmao: #ee8c6c;
    --borda: #2b352b;
    --preto: #111;
    --branco: #fff;
    --raio: 16px;
}

* { margin: 0; padding: 0; box-sizing: border-box; }

html { scroll-behavior: smooth; }

body {
    font-family: "Poppins", Arial, sans-serif;
    color: var(--preto);
    background: var(--branco);
    line-height: 1.6;
}

img { max-width: 100%; display: block; }
a { color: inherit; text-decoration: none; }

a:focus-visible {
    outline: 3px solid var(--verde-medio);
    outline-offset: 3px;
}

header.homeHeader {
    width: 100%;
    display: flex;
    padding: 20px 60px;
    justify-content: space-between;
    align-items: center;
    background-color: #ffffff;
    box-shadow: 0 6px 15px rgba(0, 0, 0, 0.08);
    position: sticky;
    top: 0;
    z-index: 1000;
}

.homeHeaderImg {
    width: 110px;
    height: auto;
    object-fit: contain;
}

.homeHeaderNav ul {
    display: flex;
    align-items: center;
    list-style: none;
    gap: 35px;
}

.homeHeaderNav a {
    text-decoration: none;
    color: #3E4C35;
    font-size: 14px;
    font-weight: 600;
    transition: 0.2s;
    gap: 70px
}


.SimpleBtn:hover {
    transition: 0.5s;
    border-bottom: 2px solid #6BBF00 ;
    font-size: 16px;
}

.RegBtn {
    background-color: #3E4C35;
    color: white;
    padding: 10px 16px;
    border-radius: 20px;
    transition: 0.3s;
}

.RegBtn:hover {
    background-color: #C0FD75;
    color: #3E4C35;
}

.logoutBtnHeader {
    color: #666666;
    padding: 8px 14px;
    border-radius: 8px;
    transition: 0.3s;
}

.logoutBtnHeader:hover {
    background-color: #fef2f2;
    color: #ef4444 !important;
}

.vdb-hamburguer-btn {
    display: none;
    flex-direction: column;
    justify-content: space-between;
    width: 30px;
    height: 22px;
    background: transparent;
    border: none;
    cursor: pointer;
    z-index: 1001;
    padding: 0;
}

.vdb-hamburguer-btn span {
    width: 100%;
    height: 3px;
    background-color: #3E4C35;
    border-radius: 4px;
    transition: all 0.3s ease;
}

.vdb-menu-overlay {
    position: fixed;
    inset: 0;
    background: rgba(17, 29, 17, 0.5);
    backdrop-filter: blur(3px);
    z-index: 9998;
    opacity: 0;
    visibility: hidden;
    transition: opacity 0.3s ease, visibility 0.3s ease;
}

.vdb-menu-lateral {
    position: fixed;
    top: 0;
    right: -300px;
    width: 300px;
    height: 100vh;
    background: #ffffff;
    z-index: 9999;
    box-shadow: -5px 0 25px rgba(0,0,0,0.15);
    display: flex;
    flex-direction: column;
    padding: 24px;
    transition: right 0.35s cubic-bezier(0.4, 0, 0.2, 1);
}

.vdb-menu-lateral.is-ativo {
    right: 0;
}

.vdb-menu-overlay.is-ativo {
    opacity: 1;
    visibility: visible;
}

.vdb-menu-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 30px;
    border-bottom: 1px solid #e2e8df;
    padding-bottom: 15px;
}

.vdb-menu-header h3 {
    color: #3E4C35;
    font-size: 1.2rem;
    font-weight: 700;
}

.vdb-fechar-menu {
    background: none;
    border: none;
    font-size: 2rem;
    color: #3E4C35;
    cursor: pointer;
    line-height: 1;
}

.vdb-menu-links {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 16px;
}

.vdb-menu-links a {
    text-decoration: none;
    color: #3E4C35;
    font-size: 1.05rem;
    font-weight: 600;
    display: block;
    padding: 10px 12px;
    border-radius: 8px;
    transition: background 0.2s, color 0.2s;
}

.vdb-menu-links a:hover {
    background-color: #EEFFF0;
}

.vdb-menu-links .vdb-sair-link {
    color: #3E4C35;
    margin-top: 20px;
    border-top: 1px solid #e2e8df;
    padding-top: 20px;
}

.vdb-menu-links .vdb-sair-link:hover {
    color: #ef4444 !important;
    background-color: #fef2f2 !important;
}


@media (max-width: 1024px) {
    .homeHeaderNav {
        display: none !important; 
    }
    .vdb-hamburguer-btn {
        display: flex !important; 
    }
    header.homeHeader {
        padding: 16px 24px;
    }
}

.menu {
    display: flex;
    align-items: center;
    gap: 34px;
    flex-wrap: wrap;
}

.menu a {
    font-size: 0.82rem;
    font-weight: 600;
    color: var(--verde-escuro);
    padding: 4px 0;
    border-bottom: 3px solid transparent;
    transition: border-color 0.2s;
}

.menu a:hover { border-bottom-color: var(--lima); }
.menu a.ativo { border-bottom-color: var(--verde-medio); }

.menu a.botao-nova {
    background: var(--verde-escuro);
    color: var(--branco);
    padding: 10px 26px;
    border: none;
    border-radius: 999px;
    transition: background 0.2s;
}

.menu a.botao-nova:hover { background: var(--verde-medio); }

.apresentacao {
    background: var(--verde-claro);
    padding: 48px 6% 110px;
}

.apresentacao-conteudo { max-width: 1200px; margin: 0 auto; }

.apresentacao h1 {
    font-size: clamp(1.8rem, 4vw, 2.6rem);
    font-weight: 700;
    line-height: 1.2;
    color: var(--verde-escuro);
    margin-bottom: 10px;
}

.apresentacao p {
    max-width: 440px;
    font-size: 1.1rem;
    font-weight: 300;
    margin-bottom: 22px;
}

.voltar {
    display: inline-block;
    font-size: 0.8rem;
    padding-left: 10px;
    transition: color 0.2s;
}

.voltar:hover { color: var(--verde-medio); }

.conteudo {
    border: 1px solid var(--borda);
    border-radius: 28px 28px 0 0;
    padding: 56px 6% 120px;
    background: var(--branco);
}

.layout {
    max-width: 1200px;
    margin: 0 auto;
    display: grid;
    grid-template-columns: minmax(0, 1.55fr) minmax(0, 1fr);
    gap: 28px;
    align-items: start;
}

.ocorrencia {
    background: var(--verde-claro);
    border: 1px solid var(--borda);
    border-radius: var(--raio);
    padding: 32px 28px 28px;
}

.cabecalho-ocorrencia {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 16px;
    flex-wrap: wrap;
    margin-bottom: 28px;
}

.cabecalho-ocorrencia strong {
    display: block;
    font-size: 0.85rem;
    font-weight: 500;
    line-height: 1.3;
}

.cabecalho-ocorrencia p {
    font-size: 1.3rem;
    font-weight: 500;
    line-height: 1.3;
}

.etiqueta-status {
    background: var(--verde-tag);
    color: #4d8a2b;
    font-size: 0.85rem;
    padding: 7px 22px;
    border-radius: 999px;
}

.etiqueta-status .ponto {
    color: #e5532d;
    font-size: 0.6rem;
    vertical-align: middle;
}

.ocorrencia h2 {
    font-size: clamp(1.5rem, 3vw, 2rem);
    font-weight: 500;
    line-height: 1.25;
    margin-bottom: 28px;
}

.informacao { margin-bottom: 20px; }

.informacao strong {
    display: block;
    font-size: 0.9rem;
    font-weight: 500;
}

.informacao p {
    padding-left: 12px;
    margin-top: 6px;
    font-size: 0.85rem;
    font-weight: 500;
    line-height: 1.5;
}

hr {
    width: 82%;
    border: none;
    border-top: 1px solid var(--borda);
    margin: 34px 0 30px 4px;
}

.ocorrencia h3 {
    font-size: 1.2rem;
    font-weight: 600;
    color: var(--verde-escuro);
    margin-bottom: 16px;
}

.descricao { margin-bottom: 40px; }

.descricao p {
    max-width: 78%;
    font-size: 0.8rem;
    font-weight: 400;
}

.galeria {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 150px));
    gap: 14px;
}

.foto {
    position: relative;
    display: block;
    height: 105px;
    border-radius: var(--raio);
    overflow: hidden;
}

.foto img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.foto::after {
    content: "↗";
    position: absolute;
    right: 5px;
    bottom: 5px;
    width: 22px;
    height: 22px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: var(--lima);
    color: var(--preto);
    font-size: 0.85rem;
    font-weight: 700;
    border: 2px solid var(--preto);
    border-radius: 7px;
}

.sem-foto {
    height: 105px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    background: var(--branco);
    border: 3px solid var(--preto);
    border-radius: var(--raio);
    color: var(--salmao);
    font-size: 0.75rem;
    font-weight: 600;
    line-height: 1.4;
}

.sem-foto span {
font-size: 0.7rem;
}

.historico {
    margin-top: 4px;
}

.linha-tempo {
    display: flex;
    flex-direction: column; 
    margin-top: 8px;
}

.evento {
    position: relative;
    display: flex;
    gap: 14px;
    padding-bottom: 72px;
}

.evento:last-child {
    padding-bottom: 0;
}

.evento::before {
    content: "";
    position: absolute;
    left: 11px;
    top: 24px;
    bottom: -4px;
    width: 2px;
    background: var(--preto);
}

.evento:last-child::before { display: none; }

.marcador {
    flex-shrink: 0;
    width: 24px;
    height: 24px;
    border-radius: 50%;
    background: var(--verde-claro);
    border: 4px solid var(--lima);
    position: relative;
    z-index: 1;
}

.evento p {
    font-size: 0.75rem;
    line-height: 1.5;
}

.evento strong {
    display: block;
    font-size: 0.75rem;
    font-weight: 700;
}

.evento.concluido .marcador {
    background: #6a9a2a;
    border-color: #6a9a2a;
}

.evento.concluido strong,
.evento.atual strong {
     color: #1f7a2e;
}

.coluna-lateral { display: flex; flex-direction: column; gap: 22px; }

.card-lateral {
    border: 1px solid var(--borda);
    border-radius: var(--raio);
    padding: 22px 18px 26px;
}

.status-card { background: var(--branco); }
.duvidas { background: var(--verde-claro); }

.card-lateral h2 {
    font-size: 1.1rem;
    font-weight: 600;
    color: var(--verde-escuro);
    padding-left: 10px;
    margin-bottom: 18px;
}

.card-lateral h3 {
    font-size: 1.1rem;
    font-weight: 600;
    color: var(--verde-escuro);
    margin-bottom: 8px;
}

.card-lateral p {
    font-size: 0.75rem;
    line-height: 1.6;
}

.status-destaque {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    background: #daf6cf;
    padding: 4px 24px 4px 4px;
    border-radius: 999px;
    margin-bottom: 14px;
}

.status-destaque strong {
    font-size: 0.75rem;
    font-weight: 700;
    color: var(--verde-escuro);
}

.bolinha {
    width: 26px;
    height: 26px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: var(--lima);
    color: var(--branco);
    font-size: 0.5rem;
    border-radius: 50%;
}

.aviso {
    margin: 28px 36px 0 -2px;
    padding: 16px 16px 18px;
    background: var(--verde-aviso);
    border-radius: 24px;
}

.aviso h3 {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 0.8rem;
    font-weight: 600;
    color: var(--preto);
    margin-bottom: 10px;
}

.icone-info {
    width: 18px;
    height: 18px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    background: #1f6a2e;
    color: var(--branco);
    font-size: 0.65rem;
    font-weight: 700;
    border-radius: 50%;
}

.duvidas h3 { 
    font-weight: 700; 
    margin-bottom: 10px; 
}

.botao-contato {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    margin-top: 16px;
    padding: 10px 20px;
    background: var(--verde-claro);
    color: var(--verde-escuro);
    font-size: 0.8rem;
    font-weight: 600;
    border: 3px solid #3a463a;
    border-radius: var(--raio);
    transition: background 0.2s;
}

.botao-contato:hover {
    background: var(--verde-tag); 
    }

.botao-nova-ocorrencia {
    display: inline-flex;
    align-items: center;
    align-self: flex-start;
    gap: 22px;
    padding: 8px 48px 8px 8px;
    background: #dff8d8;
    color: var(--verde-escuro);
    font-size: 0.9rem;
    font-weight: 600;
    border-radius: 999px;
    transition: background 0.2s, transform 0.2s;
}

.botao-nova-ocorrencia:hover {
    background: var(--verde-tag);
    transform: translateY(-2px);
}

.icone-botao {
    width: 36px;
    height: 36px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: var(--lima);
    color: var(--branco);
    font-size: 0.7rem;
    border-radius: 50%;
}

.rodape {
    background:
        radial-gradient(ellipse 45% 70% at 50% 45%, #74cd0e 0%, rgba(116, 205, 14, 0) 100%),
        linear-gradient(90deg, #a4ee77 0%, #9bea62 100%);
    color: var(--branco);
    padding: 22px 6% 14px;
    display: grid;
    grid-template-columns: auto 1fr;
    grid-template-areas:
        "logo corpo"
        "logo direitos";
    column-gap: 28px;
}

.rodape-logo { grid-area: logo; align-self: end; padding-bottom: 12px; }
.rodape .logo-imagem { height: 80px; }

.rodape-corpo {
    grid-area: corpo;
    border-left: 2px solid var(--branco);
    padding: 6px 0 8px 28px;
}

.rodape-mensagem {
    max-width: 470px;
    font-size: clamp(1.05rem, 2vw, 1.3rem);
    font-weight: 300;
    line-height: 1.45;
    margin-bottom: 28px;
}

.rodape-colunas {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, auto));
    justify-content: start;
    gap: 28px 36px;
}
.rodape-logo {
    grid-area: logo;
    align-self: center;
    display: flex;
    align-items: center;
    padding-right: 4px;
}

.rodape .logo-imagem { height: 96px; }
.rodape-coluna { display: flex; flex-direction: column; gap: 10px; }

.rodape-coluna h4 {
    font-size: 0.65rem;
    font-weight: 700;
    letter-spacing: 0.03em;
    text-transform: uppercase;
    line-height: 1.4;
    margin-bottom: 4px;
}

.rodape-coluna a {
    font-size: 0.7rem;
    font-weight: 400;
    transition: opacity 0.2s;
}

.rodape-coluna a:hover { opacity: 0.75; }

.redes { display: flex; gap: 14px; }
.redes a { color: var(--branco); }
.redes svg { width: 28px; height: 28px; display: block; }

.direitos {
    grid-area: direitos;
    font-size: 0.65rem;
    text-align: right;
    margin-top: 8px;
}

@media (max-width: 960px) {
    .layout { grid-template-columns: 1fr; }
    .rodape-colunas { grid-template-columns: repeat(2, minmax(0, auto)); }
}

@media (max-width: 720px) {
    .topo { flex-direction: column; align-items: flex-start; }
    .menu { gap: 12px 20px; }

    .apresentacao { padding-bottom: 70px; }
    .conteudo { padding: 36px 5% 70px; border-radius: 22px 22px 0 0; }
    .ocorrencia { padding: 24px 20px; }
    .galeria { grid-template-columns: 1fr 1fr; }
    .descricao p { max-width: 100%; }
    .aviso { margin-right: 0; }

    .rodape {
        grid-template-columns: 1fr;
        grid-template-areas: "logo" "corpo" "direitos";
        row-gap: 16px;
    }

    .rodape-logo { align-self: start; }
    .rodape-corpo { padding-left: 18px; }
    .direitos { text-align: left; }
}

@media (prefers-reduced-motion: reduce) {
    * { transition: none !important; scroll-behavior: auto !important; }
}
```

---

## css/noticias.css

```css
header.homeHeader {
    width: 100%;
    display: flex;
    padding: 20px 60px;
    justify-content: space-between;
    align-items: center;
    background-color: #ffffff;
    box-shadow: 0 6px 15px rgba(0, 0, 0, 0.08);
    position: sticky;
    top: 0;
    z-index: 1000;
}

.homeHeaderImg {
    width: 110px;
    height: auto;
    object-fit: contain;
}

.homeHeaderNav ul {
    display: flex;
    align-items: center;
    list-style: none;
    gap: 35px;
}

.homeHeaderNav a {
    text-decoration: none;
    color: #3E4C35;
    font-size: 14px;
    font-weight: 600;
    transition: 0.2s;
    gap: 70px
}


.SimpleBtn:hover {
    transition: 0.5s;
    border-bottom: 2px solid #6BBF00 ;
    font-size: 16px;
}

.RegBtn {
    background-color: #3E4C35;
    color: white;
    padding: 10px 16px;
    border-radius: 20px;
    transition: 0.3s;
}

.RegBtn:hover {
    background-color: #C0FD75;
    color: #3E4C35;
}

.logoutBtnHeader {
    color: #666666;
    padding: 8px 14px;
    border-radius: 8px;
    transition: 0.3s;
}

.logoutBtnHeader:hover {
    background-color: #fef2f2;
    color: #ef4444 !important;
}

.vdb-hamburguer-btn {
    display: none;
    flex-direction: column;
    justify-content: space-between;
    width: 30px;
    height: 22px;
    background: transparent;
    border: none;
    cursor: pointer;
    z-index: 1001;
    padding: 0;
}

.vdb-hamburguer-btn span {
    width: 100%;
    height: 3px;
    background-color: #3E4C35;
    border-radius: 4px;
    transition: all 0.3s ease;
}

.vdb-menu-overlay {
    position: fixed;
    inset: 0;
    background: rgba(17, 29, 17, 0.5);
    backdrop-filter: blur(3px);
    z-index: 9998;
    opacity: 0;
    visibility: hidden;
    transition: opacity 0.3s ease, visibility 0.3s ease;
}

.vdb-menu-lateral {
    position: fixed;
    top: 0;
    right: -300px;
    width: 300px;
    height: 100vh;
    background: #ffffff;
    z-index: 9999;
    box-shadow: -5px 0 25px rgba(0,0,0,0.15);
    display: flex;
    flex-direction: column;
    padding: 24px;
    transition: right 0.35s cubic-bezier(0.4, 0, 0.2, 1);
}

.vdb-menu-lateral.is-ativo {
    right: 0;
}

.vdb-menu-overlay.is-ativo {
    opacity: 1;
    visibility: visible;
}

.vdb-menu-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 30px;
    border-bottom: 1px solid #e2e8df;
    padding-bottom: 15px;
}

.vdb-menu-header h3 {
    color: #3E4C35;
    font-size: 1.2rem;
    font-weight: 700;
}

.vdb-fechar-menu {
    background: none;
    border: none;
    font-size: 2rem;
    color: #3E4C35;
    cursor: pointer;
    line-height: 1;
}

.vdb-menu-links {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 16px;
}

.vdb-menu-links a {
    text-decoration: none;
    color: #3E4C35;
    font-size: 1.05rem;
    font-weight: 600;
    display: block;
    padding: 10px 12px;
    border-radius: 8px;
    transition: background 0.2s, color 0.2s;
}

.vdb-menu-links a:hover {
    background-color: #EEFFF0;
}

.vdb-menu-links .vdb-sair-link {
    color: #3E4C35;
    margin-top: 20px;
    border-top: 1px solid #e2e8df;
    padding-top: 20px;
}

.vdb-menu-links .vdb-sair-link:hover {
    color: #ef4444 !important; 
    background-color: #fef2f2 !important; 
}

@media (max-width: 1025px) {
    .homeHeaderNav {
        display: none !important; 
    }
    .vdb-hamburguer-btn {
        display: flex !important; 
    }
    header.homeHeader {
        padding: 16px 24px;
    }
}


.colunaNoticias {
  display: flex;
  flex-direction: column;
  gap: 40px;
  min-width: 0;
}

.avisosImportantes,
.ultimasNoticias {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.avisosImportantes h2,
.ultimasNoticias h2 {
  font-size: 24px;
  font-weight: 700;
  color: var(--verdeTitulo);
}

.avisoCard {
  display: flex;
  align-items: flex-start;
  gap: 16px;
  padding: 18px 20px;
  border: 1px solid #cfe6c4;
  border-radius: 16px;
  background-color: #fff;
}

.avisoIcone {
  display: grid;
  flex-shrink: 0;
  place-items: center;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  background-color: var(--verdeCard);
  border: 2px solid var(--verdeBorda);
  font-weight: 700;
  color: var(--verdeEscuro);
}

.avisoCard:has(.avisoUrgente) .avisoIcone {
  background-color: #ffe3c2;
  border-color: #f0a24a;
  color: #8a4300;
}

.avisoTexto {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.avisoEtiquetas,
.noticiaEtiquetas {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 10px;
}

.avisoEtiquetas p,
.noticiaEtiquetas p {
  font-size: 13px;
  color: #4a4a4a;
}

.avisoTag,
.noticiaTag {
  padding: 2px 12px;
  border-radius: 999px;
  background-color: var(--verdeCard);
  font-size: 12px;
  font-weight: 600;
  color: var(--verdeTitulo);
}

.avisoUrgente {
  background-color: #ffd9a8;
  color: #7a3a00;
}

.avisoTexto h3 {
  font-size: 18px;
  font-weight: 700;
  color: var(--verdeEscuro);
}

.avisoTexto > p {
  font-size: 14px;
}

.filtrosNoticias fieldset {
  position: relative;
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.filtrosNoticias legend {
  margin-bottom: 10px;
  padding: 0;
  font-size: 14px;
  font-weight: 600;
}

.filtrosNoticias input {
  position: absolute;
  opacity: 0;
  width: 1px;
  height: 1px;
}

.filtrosNoticias label {
  padding: 6px 18px;
  border: 1.5px solid var(--cinzaBorda);
  border-radius: 999px;
  background-color: #fff;
  font-size: 14px;
  cursor: pointer;
}

.filtrosNoticias label:hover {
  border-color: var(--verdeEscuro);
}

.filtrosNoticias input:checked + label {
  border-color: var(--verdeVivo);
  background-color: var(--verdeVivo);
  font-weight: 500;
  color: var(--verdeEscuro);
}

.filtrosNoticias input:checked + label::before {
  content: "✓ ";
}

.filtrosNoticias input:focus-visible + label {
  outline: 3px solid var(--verdeEscuro);
  outline-offset: 2px;
}

.gradeNoticias {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 20px;
}

.noticiaCard {
  display: flex;
  flex-direction: column;
  overflow: hidden;
  border: 1px solid #cfe6c4;
  border-radius: 16px;
  background-color: #fff;
}

.noticiaCard > img {
  width: 100%;
  height: 160px;
  background-color: var(--verdeFundo);
  object-fit: cover;
  font-size: 13px;
  color: #4a4a4a;
}

.noticiaCardTexto {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 8px;
  flex: 1;
  padding: 16px;
}

.noticiaCardTexto h3 {
  font-size: 16px;
  font-weight: 700;
  line-height: 1.3;
  color: var(--verdeEscuro);
}

.noticiaCardTexto > p {
  font-size: 13px;
}

.noticiaCardTexto a {
  margin-top: auto;
  font-size: 13px;
  font-weight: 600;
  color: var(--verdeTitulo);
}

.semNoticias {
  padding: 24px;
  border: 1px dashed var(--verdeBorda);
  border-radius: 16px;
  text-align: center;
  font-weight: 500;
}

.receberAvisos form {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.receberAvisos label {
  font-size: 14px;
  font-weight: 600;
}

.receberAvisos input {
  width: 100%;
  padding: 10px 14px;
  border: 1.5px solid var(--cinzaBorda);
  border-radius: 8px;
  background-color: #fff;
  font-size: 14px;
}

.receberAvisos input[aria-invalid="true"] {
  border-color: #b3261e;
}

.receberAvisos .erroCampo {
  font-size: 13px;
  font-weight: 500;
  color: #b3261e;
}

.receberAvisos button {
  margin-top: 4px;
  background-color: var(--verdeEscuro);
  color: #fff;
}

.receberAvisos button:hover {
  background-color: var(--verdeTitulo);
}

.fiqueAtento ul {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.fiqueAtento li {
  position: relative;
  padding-left: 18px;
}

.fiqueAtento li::before {
  content: "";
  position: absolute;
  left: 0;
  top: 8px;
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background-color: var(--verdeVivo);
}

.fiqueAtento strong {
  color: var(--verdeTitulo);
}

@media (max-width: 640px) {
  .gradeNoticias {
    grid-template-columns: minmax(0, 1fr);
  }
}

```

---

## css/avaliacoes.css

```css
header.homeHeader {
    width: 100%;
    display: flex;
    padding: 20px 60px;
    justify-content: space-between;
    align-items: center;
    background-color: #ffffff;
    box-shadow: 0 6px 15px rgba(0, 0, 0, 0.08);
    position: sticky;
    top: 0;
    z-index: 1000;
}

.homeHeaderImg {
    width: 110px;
    height: auto;
    object-fit: contain;
}

.homeHeaderNav ul {
    display: flex;
    align-items: center;
    list-style: none;
    gap: 35px;
}

.homeHeaderNav a {
    text-decoration: none;
    color: #3E4C35;
    font-size: 14px;
    font-weight: 600;
    transition: 0.2s;
    gap: 70px
}


.SimpleBtn:hover {
    transition: 0.5s;
    border-bottom: 2px solid #6BBF00 ;
    font-size: 16px;
}

.RegBtn {
    background-color: #3E4C35;
    color: white;
    padding: 10px 16px;
    border-radius: 20px;
    transition: 0.3s;
}

.RegBtn:hover {
    background-color: #C0FD75;
    color: #3E4C35;
}

.logoutBtnHeader {
    color: #666666;
    padding: 8px 14px;
    border-radius: 8px;
    transition: 0.3s;
}

.logoutBtnHeader:hover {
    background-color: #fef2f2;
    color: #ef4444 !important;
}

.vdb-hamburguer-btn {
    display: none;
    flex-direction: column;
    justify-content: space-between;
    width: 30px;
    height: 22px;
    background: transparent;
    border: none;
    cursor: pointer;
    z-index: 1001;
    padding: 0;
}

.vdb-hamburguer-btn span {
    width: 100%;
    height: 3px;
    background-color: #3E4C35;
    border-radius: 4px;
    transition: all 0.3s ease;
}

.vdb-menu-overlay {
    position: fixed;
    inset: 0;
    background: rgba(17, 29, 17, 0.5);
    backdrop-filter: blur(3px);
    z-index: 9998;
    opacity: 0;
    visibility: hidden;
    transition: opacity 0.3s ease, visibility 0.3s ease;
}

.vdb-menu-lateral {
    position: fixed;
    top: 0;
    right: -300px;
    width: 300px;
    height: 100vh;
    background: #ffffff;
    z-index: 9999;
    box-shadow: -5px 0 25px rgba(0,0,0,0.15);
    display: flex;
    flex-direction: column;
    padding: 24px;
    transition: right 0.35s cubic-bezier(0.4, 0, 0.2, 1);
}

.vdb-menu-lateral.is-ativo {
    right: 0;
}

.vdb-menu-overlay.is-ativo {
    opacity: 1;
    visibility: visible;
}

.vdb-menu-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 30px;
    border-bottom: 1px solid #e2e8df;
    padding-bottom: 15px;
}

.vdb-menu-header h3 {
    color: #3E4C35;
    font-size: 1.2rem;
    font-weight: 700;
}

.vdb-fechar-menu {
    background: none;
    border: none;
    font-size: 2rem;
    color: #3E4C35;
    cursor: pointer;
    line-height: 1;
}

.vdb-menu-links {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 16px;
}

.vdb-menu-links a {
    text-decoration: none;
    color: #3E4C35;
    font-size: 1.05rem;
    font-weight: 600;
    display: block;
    padding: 10px 12px;
    border-radius: 8px;
    transition: background 0.2s, color 0.2s;
}

.vdb-menu-links a:hover {
    background-color: #EEFFF0;
}


.vdb-menu-links .vdb-sair-link {
    color: #3E4C35;
    margin-top: 20px;
    border-top: 1px solid #e2e8df;
    padding-top: 20px;
}

.vdb-menu-links .vdb-sair-link:hover {
    color: #ef4444 !important; 
    background-color: #fef2f2 !important; 
}


@media (max-width: 1024px) {
    .homeHeaderNav {
        display: none !important; 
    }
    .vdb-hamburguer-btn {
        display: flex !important;
    }
    header.homeHeader {
        padding: 16px 24px;
    }
}

.colunaAvaliacoes {
  display: flex;
  flex-direction: column;
  gap: 24px;
  min-width: 0;
}

.estrelas {
  display: flex;
  gap: 2px;
  font-size: 18px;
  line-height: 1;
  color: #d3dccd;
}

.estrelas .cheia {
  color: #ff9800;
}

.resumoAvaliacoes {
  display: flex;
  align-items: center;
  gap: 40px;
  padding: 32px;
  border: 1px solid var(--verdeBorda);
  border-radius: 20px;
  background-color: #fff;
}

.notaMedia {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  width: 200px;
}

.notaNumero {
  font-size: 64px;
  font-weight: 700;
  line-height: 1;
  color: var(--verdeTitulo);
}

.notaMedia .estrelas {
  font-size: 22px;
}

.totalAvaliacoes {
  font-size: 14px;
  color: #4a4a4a;
}

.distribuicao {
  display: flex;
  flex-direction: column;
  gap: 12px;
  flex: 1;
}

.linhaDistribuicao {
  display: grid;
  grid-template-columns: 72px 1fr 40px;
  align-items: center;
  gap: 12px;
  font-size: 14px;
}

.linhaDistribuicao span {
  text-align: right;
  color: #4a4a4a;
}

progress {
  width: 100%;
  height: 10px;
  border: 0;
  border-radius: 999px;
  background-color: var(--verdeCard);
  appearance: none;
  overflow: hidden;
}

progress::-webkit-progress-bar {
  background-color: var(--verdeCard);
}

progress::-webkit-progress-value {
  border-radius: 999px;
  background-color: var(--verdeBarra);
}

progress::-moz-progress-bar {
  border-radius: 999px;
  background-color: var(--verdeBarra);
}

.filtrosAvaliacoes {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 12px;
}

.filtrosAvaliacoes fieldset {
  position: relative;
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.filtrosAvaliacoes input[type="radio"] {
  position: absolute;
  opacity: 0;
  width: 1px;
  height: 1px;
}

.filtrosAvaliacoes fieldset label {
  padding: 8px 18px;
  border: 1.5px solid var(--verdeBarra);
  border-radius: 999px;
  background-color: #fff;
  font-size: 14px;
  color: var(--verdeTitulo);
  cursor: pointer;
}

.filtrosAvaliacoes fieldset label:hover {
  background-color: var(--verdeCard);
}

.filtrosAvaliacoes input:checked + label {
  border-color: var(--verdeEscuro);
  background-color: var(--verdeEscuro);
  font-weight: 500;
  color: #fff;
}

.filtrosAvaliacoes input:focus-visible + label {
  outline: 3px solid var(--verdeEscuro);
  outline-offset: 2px;
}

.filtrosAvaliacoes select {
  padding: 8px 18px;
  border: 1.5px solid var(--verdeBarra);
  border-radius: 999px;
  background-color: #fff;
  font-size: 14px;
  color: var(--verdeTitulo);
}

.listaAvaliacoes {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.avaliacaoCard {
  display: flex;
  flex-direction: column;
  gap: 14px;
  padding: 28px;
  border: 1px solid #dbe3d8;
  border-radius: 20px;
  background-color: #fff;
}

.avaliacaoTopo {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}

.avaliacaoAutor {
  display: flex;
  align-items: center;
  gap: 14px;
}

.avatar {
  display: grid;
  flex-shrink: 0;
  place-items: center;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background-color: #c4f0b4;
  font-weight: 600;
  color: var(--verdeTitulo);
}

.avaliacaoAutor h3 {
  font-size: 16px;
  font-weight: 600;
}

.avaliacaoAutor p {
  font-size: 13px;
  color: #4a4a4a;
}

.avaliacaoCard h4 {
  font-size: 18px;
  font-weight: 600;
  color: var(--verdeTitulo);
}

.avaliacaoCard > p {
  font-size: 15px;
}

.respostaEquipe {
  display: flex;
  flex-direction: column;
  gap: 6px;
  padding: 16px 18px;
  border: 1px solid var(--verdeBorda);
  border-radius: 12px;
  background-color: var(--verdeCard);
}

.respostaEquipe strong {
  font-size: 13px;
  color: var(--verdeTitulo);
}

.respostaEquipe p {
  font-size: 14px;
}

.avaliacaoRodape {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}

.avaliacaoTag {
  padding: 6px 14px;
  border-radius: 999px;
  background-color: var(--verdeCard);
  font-size: 12px;
  font-weight: 500;
  color: var(--verdeTitulo);
}

.botaoUtil {
  padding: 4px 12px;
  border: 1px solid transparent;
  border-radius: 999px;
  background-color: transparent;
  font-size: 13px;
  color: #4a4a4a;
}

.botaoUtil:hover {
  border-color: var(--verdeBorda);
}

.botaoUtil[aria-pressed="true"] {
  background-color: var(--verdeCard);
  border-color: var(--verdeBorda);
  font-weight: 600;
  color: var(--verdeTitulo);
}

.semAvaliacoes {
  padding: 24px;
  border: 1px dashed var(--verdeBorda);
  border-radius: 16px;
  text-align: center;
  font-weight: 500;
}

.paginacao ul {
  display: flex;
  justify-content: center;
  gap: 8px;
}

.paginacao a {
  display: grid;
  place-items: center;
  width: 40px;
  height: 40px;
  border: 1.5px solid var(--verdeBarra);
  border-radius: 10px;
  font-weight: 500;
  color: var(--verdeTitulo);
  text-decoration: none;
}

.paginacao a:hover {
  background-color: var(--verdeCard);
}

.paginacao a[aria-current="page"] {
  border-color: var(--verdeEscuro);
  background-color: var(--verdeEscuro);
  color: #fff;
}

.deixeAvaliacao form {
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.deixeAvaliacao h2 {
  font-size: 20px;
}

.deixeAvaliacao label,
.deixeAvaliacao legend {
  display: block;
  margin-bottom: 8px;
  padding: 0;
  font-size: 14px;
  font-weight: 500;
}

.notaAvaliacao {
  position: relative;
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.notaAvaliacao legend {
  width: 100%;
}

.notaAvaliacao input {
  position: absolute;
  opacity: 0;
  width: 1px;
  height: 1px;
}

.notaAvaliacao label {
  margin: 0 !important;
  font-size: 32px;
  line-height: 1;
  color: #c3d6bd;
  cursor: pointer;
}

.notaAvaliacao label.ativa {
  color: #ff9800;
}

.notaAvaliacao input:focus-visible + label {
  outline: 3px solid var(--verdeEscuro);
  outline-offset: 3px;
}

.campoAvaliacao input,
.campoAvaliacao textarea {
  width: 100%;
  padding: 12px 16px;
  border: 1.5px solid var(--verdeBorda);
  border-radius: 12px;
  background-color: #fff;
  font-size: 14px;
}

.campoAvaliacao textarea {
  min-height: 120px;
  resize: vertical;
}

.campoAvaliacao input::placeholder,
.campoAvaliacao textarea::placeholder {
  color: #767676;
}

.campoAvaliacao [aria-invalid="true"] {
  border-color: #b3261e;
}

.contador {
  margin-top: 4px;
  text-align: right;
  font-size: 12px !important;
  color: #4a4a4a;
}

.erroCampo {
  margin-top: 6px;
  font-size: 13px !important;
  font-weight: 500;
  color: #b3261e;
}

.deixeAvaliacao button {
  width: 100%;
  padding: 14px 24px;
  border: 0;
  border-radius: 999px;
  background-color: var(--verdeEscuro);
  font-size: 15px;
  font-weight: 600;
  color: #fff;
}

.deixeAvaliacao button:hover {
  background-color: var(--verdeTitulo);
}

aside section.importanteAvaliacao {
  flex-direction: row;
  align-items: flex-start;
  gap: 12px;
  padding: 20px;
  border-radius: 16px;
  background-color: #a9dba0;
}

.iconeInfo {
  display: grid;
  flex-shrink: 0;
  place-items: center;
  width: 28px;
  height: 28px;
  border-radius: 50%;
  background-color: var(--verdeEscuro);
  font-size: 14px;
  font-weight: 700;
  color: #fff;
}

.importanteAvaliacao h3 {
  font-size: 16px;
  font-weight: 600;
}

.importanteAvaliacao p {
  font-size: 13px !important;
}

.perguntasFrequentes {
  gap: 0 !important;
}

.perguntasFrequentes h2 {
  margin-bottom: 8px;
}

.perguntasFrequentes details {
  padding: 14px 0;
  border-bottom: 1px solid var(--verdeBorda);
}

.perguntasFrequentes details:last-of-type {
  border-bottom: 0;
}

.perguntasFrequentes summary {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  font-size: 14px;
  font-weight: 600;
  color: var(--verdeEscuro);
  list-style: none;
  cursor: pointer;
}

.perguntasFrequentes summary::-webkit-details-marker {
  display: none;
}

.perguntasFrequentes summary::after {
  content: "";
  flex-shrink: 0;
  width: 20px;
  height: 20px;
  background-color: var(--verdeTitulo);
  mask: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='black' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='M6 9l6 6 6-6'/%3E%3C/svg%3E")
    center / contain no-repeat;
}

.perguntasFrequentes details[open] summary::after {
  transform: rotate(180deg);
}

.perguntasFrequentes details p {
  margin-top: 8px;
  font-size: 13px;
}

@media (max-width: 640px) {
  .resumoAvaliacoes {
    flex-direction: column;
    align-items: stretch;
    padding: 24px;
  }

  .notaMedia {
    width: 100%;
  }

  .avaliacaoTopo {
    flex-direction: column;
    align-items: flex-start;
  }

  .avaliacaoCard {
    padding: 20px;
  }
}

```

---

## css/termos-de-uso.css

```css
.heardertermosdeuso{
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #b5dea8;
}

.paragrafotermosdeuso{
  border-bottom: 1px solid #b5dea8;
  padding-bottom: 20px;
  margin: 0px 15px;
}

p{
  margin: 20px;
}

h1{
  color: #123D27;
  margin: 20px;
}

ol{
  color: #123D27;
}

.contatotermosdeuso{
  display: grid;
  columns: 2px;
  border: 2px solid;
  border-radius: 20px;
  color: #b5dea8;
  margin: 0px 20px;
  margin-right: 2020px;
}

.emailtermosdeuso{
  display: flex;
  align-items: center;
  color: #123D27;
  margin: 0px 20px;
}

.telefonetermosdeuso{
  display: flex;
  align-items: center;
  color: #123D27;
  margin: 0px 20px;
}

.btntermosdeuso{
background-color: transparent;
border-radius: 20px;
color: #b5dea8;
margin-top: 20px;
margin-left: 20px;
}


.navtermosdeuso a{
  text-decoration: none;
  color: #123D27;
}

.rodapetermosdeuso{
  background-color: #b5dea8;
  color: #123D27;
  display: flex;
  justify-content: center;
  margin-top: 40px;
}
```

---

## css/politica-de-privacidade.css

```css
.headerpoliticadeprivacidade{
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #b5dea8;
}

.paragrafopoliticadeprivacidade{
   border-bottom: 1px solid #b5dea8;
  padding-bottom: 20px;
  margin: 0px 15px;
}

p{
  margin: 20px;
}

h1{
   color: #123D27;
   margin: 20px;
}

ol{
  color: #123D27;
}

.contatopoliticadeprivacidade{
  display: grid;
  columns: 2px;
  border: 2px solid;
  border-radius: 20px;
  color: #b5dea8;
  margin: 0px 20px;
  margin-right: 2020px;
}

.emailpoliticadeprivacidade{
display: flex;
  align-items: center;
  color: #123D27;
  margin: 0px 20px;
}

.telefonepoliticadeprivacidade{
   display: flex;
  align-items: center;
  color: #123D27;
  margin: 0px 20px;
}

.btnpoliticadeprivacidade{
  background-color: transparent;
border-radius: 20px;
color: #b5dea8;
margin-top: 20px;
margin-left: 20px;
}

.btnpoliticadeprivacidade a:hover{
  color: black;
  padding-bottom:0.5s;
  cursor: pointer;
}

.navpoliticadeprivacidade a{
   text-decoration: none;
  color: #123D27;
}

  .rodapepoliticadeprivacidade{
    background-color: #b5dea8;
  color: #123D27;
  display: flex;
  justify-content: center;
  margin-top: 40px;
  }
```
