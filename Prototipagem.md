# Nome/Propósito
**Pizza pra Galera** – Sistema customizado de venda de pizzas online. 

# Business Case
Com a grande crescente do mercado de delivery, principalmente após a pandemia global, nosso sistema visa tornar mais fácil e descomplicado a compra de pizzas. Nosso sistema oferecerá uma busca de pizza precisa, essa precisão facilitará nossos clientes, pois poderão buscar a pizza do tamanho e sabor ideal.

# Processo de Negócio Principal
O usuário entra no sistema e escolhe o tamanho da pizza, quantidade de sabores e sabores, que serão catalogados pelos administradores das pizzarias. O cliente poderá acrescentar ingredientes a sua pizza. Após escolher a pizza e o estabelecimento que irá comprar, o cliente terá uma tela de comentários onde poderá fazer observações para o fornecedor. O usuário confirma a pizza que deseja e o método de pagamento, que terá um menu de opções. Quando o pagamento for confirmado o cliente será notificado e saberá o tempo até a pizza ficar pronta. O fornecedor confirmará se a pizza está pronta ou não. 

# Entidades
* Cliente **(Victor)**
* Pizza **(Caique)**
* Ingrediente **(Pedro)**
* Produto **(Saulo)**
* Carrinho **(Todos)**

# Casos de Uso
* Manter Cliente **(CRUD)**
* Manter Pizza **(CRUD)**
* Manter Ingrediente **(CRUD)**
* Manter Produto **(CRUD)**
* Manter Carrinho **(CRUD)**
* Fazer Login **(CRUD)**

#  Telas a projetar

* Tela de login
* Tela de cadastro
* Tela de cardápio
* Tela de escolha de sabores
* Tela de ingredientes adicionais
* Tela de finalização do pedido
* Tela de pagamento


# Matriz CRUD
<html>
<body>
<!--StartFragment--><div class="OutlineElement Ltr SCXW22165164 BCX0" style="margin: 0px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent; overflow: visible; cursor: text; clear: both; position: relative; direction: ltr; color: rgb(0, 0, 0); font-family: &quot;Segoe UI&quot;, &quot;Segoe UI Web&quot;, Arial, Verdana, sans-serif; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p class="Paragraph SCXW22165164 BCX0" paraid="1538260587" paraeid="{6ee7eba6-d7a7-4b9b-82bc-4ca1b2b16695}{162}" style="margin: 0px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent; overflow-wrap: break-word; white-space: pre-wrap; font-weight: normal; font-style: normal; vertical-align: baseline; font-kerning: none; background-color: transparent; color: windowtext; text-align: center; text-indent: 0px;"><span data-contrast="auto" xml:lang="PT-BR" lang="PT-BR" class="TextRun SCXW22165164 BCX0" style="margin: 0px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent; font-variant-ligatures: none !important; font-size: 16pt; line-height: 28.0583px; font-family: Calibri, Calibri_EmbeddedFont, Calibri_MSFontService, sans-serif; font-weight: bold;"><span class="NormalTextRun SCXW22165164 BCX0" style="margin: 0px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent;"> </span></span><span class="EOP SCXW22165164 BCX0" data-ccp-props="{&quot;201341983&quot;:0,&quot;335551550&quot;:2,&quot;335551620&quot;:2,&quot;335559739&quot;:160,&quot;335559740&quot;:259}" style="margin: 0px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent; font-size: 16pt; line-height: 28.0583px; font-family: Calibri, Calibri_EmbeddedFont, Calibri_MSFontService, sans-serif;"> </span></p></div><div class="OutlineElement Ltr SCXW22165164 BCX0" style="margin: 0px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent; overflow: visible; cursor: text; clear: both; position: relative; direction: ltr; color: rgb(0, 0, 0); font-family: &quot;Segoe UI&quot;, &quot;Segoe UI Web&quot;, Arial, Verdana, sans-serif; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="TableContainer Ltr SCXW22165164 BCX0" style="margin: 2px 0px 2px -5px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent; overflow: visible; position: relative; display: flex; justify-content: center;"><div id="{3e51bd12-e5a4-4aa4-bec6-276cb2aaf90b}{70}" class="WACAltTextDescribedBy SCXW22165164 BCX0" aria-hidden="true" style="margin: 0px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent; position: absolute; visibility: hidden; z-index: -100;"></div>

Casos de Uso | Cliente | Administrador
-- | -- | --
Criar Login | CR | CRUD
Manter Pizza | R | CRUD
Manter Ingrediente | RU | CRUD
Manter Produto | R | CRUD
Manter Carrinho | RU | CRUD
Fazer Login | RU | CRUD
Alterar Ingrediente | RU | CRUD
Alterar Produto do Carrinho | RU | CRUD
Confirmar Carrinho | RU | CRUD
Alterar Senha | RU | CRUD
Retirar Produto do Carrinho | RD | CRUD
Criar Login de Administrador | R | CRUD
Confirmar Pizza | R | CRUD

</div></div><div class="OutlineElement Ltr SCXW22165164 BCX0" style="margin: 0px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent; overflow: visible; cursor: text; clear: both; position: relative; direction: ltr; color: rgb(0, 0, 0); font-family: &quot;Segoe UI&quot;, &quot;Segoe UI Web&quot;, Arial, Verdana, sans-serif; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p class="Paragraph SCXW22165164 BCX0" paraid="1677525097" paraeid="{82c29c68-54b7-4ab9-bcf4-d47b6cb29e73}{226}" style="margin: 0px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent; overflow-wrap: break-word; white-space: pre-wrap; font-weight: normal; font-style: normal; vertical-align: baseline; font-kerning: none; background-color: transparent; color: windowtext; text-align: left; text-indent: 0px;"><span data-contrast="auto" xml:lang="PT-BR" lang="PT-BR" class="TextRun SCXW22165164 BCX0" style="margin: 0px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent; font-variant-ligatures: none !important; font-size: 11pt; line-height: 19.425px; font-family: Calibri, Calibri_EmbeddedFont, Calibri_MSFontService, sans-serif;"><span class="NormalTextRun SCXW22165164 BCX0" style="margin: 0px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent;"></span></span><span class="EOP SCXW22165164 BCX0" data-ccp-props="{&quot;201341983&quot;:0,&quot;335559739&quot;:160,&quot;335559740&quot;:259}" style="margin: 0px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent; font-size: 11pt; line-height: 19.425px; font-family: Calibri, Calibri_EmbeddedFont, Calibri_MSFontService, sans-serif;"> </span></p></div><!--EndFragment-->
</body>
</html>

# Matriz Entidade x Perfil
<html>
<body>
<!--StartFragment--><div class="OutlineElement Ltr SCXW234367356 BCX0" style="margin: 0px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent; overflow: visible; cursor: text; clear: both; position: relative; direction: ltr; color: rgb(0, 0, 0); font-family: &quot;Segoe UI&quot;, &quot;Segoe UI Web&quot;, Arial, Verdana, sans-serif; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="TableContainer Ltr SCXW234367356 BCX0" style="margin: 2px 0px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent; overflow: visible; position: relative; display: flex; justify-content: center;">

Casos de Uso | Cliente | Administrador
-- | -- | --
Criar Login | X | X
Manter Pizza |   | X
Manter Ingrediente |   | X
Manter Produto |   | X
Manter Carrinho |   | X
Fazer Login | X | X
Alterar Ingrediente | X |  
Alterar Produto do Carrinho | X |  
Confirmar Carrinho | X |  
Alterar Senha | X |  
Retirar Produto do Carrinho | X |  
Criar Login de Administrador |   | X
Confirmar Pizza |   | X

</div></div><div class="OutlineElement Ltr SCXW234367356 BCX0" style="margin: 0px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent; overflow: visible; cursor: text; clear: both; position: relative; direction: ltr; color: rgb(0, 0, 0); font-family: &quot;Segoe UI&quot;, &quot;Segoe UI Web&quot;, Arial, Verdana, sans-serif; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p class="Paragraph SCXW234367356 BCX0" paraid="617538866" paraeid="{cfaea2f7-c552-463a-9110-2adde6d6296b}{14}" style="margin: 0px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent; overflow-wrap: break-word; white-space: pre-wrap; font-weight: normal; font-style: normal; vertical-align: baseline; font-kerning: none; background-color: transparent; color: windowtext; text-align: left; text-indent: 0px;"><span data-contrast="auto" xml:lang="PT-BR" lang="PT-BR" class="TextRun SCXW234367356 BCX0" style="margin: 0px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent; font-variant-ligatures: none !important; font-size: 11pt; line-height: 19.425px; font-family: Calibri, Calibri_EmbeddedFont, Calibri_MSFontService, sans-serif;"><span class="NormalTextRun SCXW234367356 BCX0" style="margin: 0px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent;"></span></span><span class="EOP SCXW234367356 BCX0" data-ccp-props="{&quot;201341983&quot;:0,&quot;335559739&quot;:160,&quot;335559740&quot;:259}" style="margin: 0px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent; font-size: 11pt; line-height: 19.425px; font-family: Calibri, Calibri_EmbeddedFont, Calibri_MSFontService, sans-serif;"> </span></p></div><!--EndFragment-->
</body>
</html>

