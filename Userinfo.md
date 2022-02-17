$nomention
$suppressErrors[**❌ | Você não me deu um `id` válido!**]
$if[$isNumber[$message[1]]==false]
$color[FF0000]
$suppressErrors[❌ | Você não ne deu um `id` válido!]
$onlyIf[$guildID!=;]$suppressErrors[**Não encontrei o usuário!**]
$onlyIf[$findUser[$message[1]]==false;O `id` que você me deu está errado tente dnv com um id correto]
$color[#$random[100;9999]]
$title[ Informações do usuário ]
$description[
$username[$findUser[$mentioned[1]]]

📓 Tag do Discord
`$username[$findUser[$mentioned[1]]]#$discriminator[$findUser[$mentioned[1]]]`

💻 ID do Discord
`$findUser[$mentioned[1]]`

📆 Conta criada há
`$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replacepText[/$splitText[3]/;/01/;1;1];/02/;2;1];/03/;3;1];/04/;4;1];/05/;5;1];/06/;6;1];/07/;7;1];/08/;8;1];/09/;9;1];/10/;10;1];/11/;11;1];/12/;12;1];/13/;13;1];/14/;14;1];/15/;15;1];/16/;16;1];/17/;17;1];/18/;18;1];/19/;19;1];/20/;20;1];/21/;21;1];/22/;22;1];/23/;23;1];/24/;24;1];/25/;25;1];/26/;26;1];/27/;27;1];/28/;28;1];/29/;29;1];/30/;30;1];/31/;31;1] de $replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[/$splitText[2]/;/01/;janeiro;1];/02/;fevereiro;1];/03/;marÃ§o;1];/04/;abril;1];/05/;maio;1];/06/;junho;1];/07/;julho;1];/08/;agosto;1];/09/;setembro;1];/10/;outubro;1];/11/;novembro;1];/12/;dezembro;1] de $splitText[1]
$textSplit[$userJoinedDiscord[$replaceText[$replaceText[$isNumber[$message[1]];true;$message[1];1];false;$findUser[$mentioned[1]];1]]-;-]`

🌟Entrou há
`$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[/$splitText[3]/;/01/;1;1];/02/;2;1];/03/;3;1];/04/;4;1];/05/;5;1];/06/;6;1];/07/;7;1];/08/;8;1];/09/;9;1];/10/;10;1];/11/;11;1];/12/;12;1];/13/;13;1];/14/;14;1];/15/;15;1];/16/;16;1];/17/;17;1];/18/;18;1];/19/;19;1];/20/;20;1];/21/;21;1];/22/;22;1];/23/;23;1];/24/;24;1];/25/;25;1];/26/;26;1];/27/;27;1];/28/;28;1];/29/;29;1];/30/;30;1];/31/;31;1] de $replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[/$splitText[2]/;/01/;janeiro;1];/02/;fevereiro;1];/03/;marÃ§o;1];/04/;abril;1];/05/;maio;1];/06/;junho;1];/07/;julho;1];/08/;agosto;1];/09/;setembro;1];/10/;outubro;1];/11/;novembro;1];/12/;dezembro;1] de $splitText[1]
$textSplit[$userJoined[$replaceText[$replaceText[$isNumber[$message[1]];true;$message[1];1];false;$findUser[$mentioned[1]];1]]-;-]`
]]
$thumbnail[$userAvatar[$findUser[$mentioned[1]]]]
$else
$if[$isNumber[$message[1]]==true]$color[FF0000]
$color[#$random[100;9999]]
$title[ Informações do usuário ]
$description[
$username[$findUser[$mentioned[1]]]

📓 Tag do Discord
`$username[$findUser[$mentioned[1]]]#$discriminator[$findUser[$mentioned[1]]]`

💻 ID do Discord
`$findUser[$mentioned[1]]`

📆 Conta criada há
`$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replacepText[/$splitText[3]/;/01/;1;1];/02/;2;1];/03/;3;1];/04/;4;1];/05/;5;1];/06/;6;1];/07/;7;1];/08/;8;1];/09/;9;1];/10/;10;1];/11/;11;1];/12/;12;1];/13/;13;1];/14/;14;1];/15/;15;1];/16/;16;1];/17/;17;1];/18/;18;1];/19/;19;1];/20/;20;1];/21/;21;1];/22/;22;1];/23/;23;1];/24/;24;1];/25/;25;1];/26/;26;1];/27/;27;1];/28/;28;1];/29/;29;1];/30/;30;1];/31/;31;1] de $replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[/$splitText[2]/;/01/;janeiro;1];/02/;fevereiro;1];/03/;marÃ§o;1];/04/;abril;1];/05/;maio;1];/06/;junho;1];/07/;julho;1];/08/;agosto;1];/09/;setembro;1];/10/;outubro;1];/11/;novembro;1];/12/;dezembro;1] de $splitText[1]
$textSplit[$userJoinedDiscord[$replaceText[$replaceText[$isNumber[$message[1]];true;$message[1];1];false;$findUser[$mentioned[1]];1]]-;-]`

🌟Entrou há
`$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[/$splitText[3]/;/01/;1;1];/02/;2;1];/03/;3;1];/04/;4;1];/05/;5;1];/06/;6;1];/07/;7;1];/08/;8;1];/09/;9;1];/10/;10;1];/11/;11;1];/12/;12;1];/13/;13;1];/14/;14;1];/15/;15;1];/16/;16;1];/17/;17;1];/18/;18;1];/19/;19;1];/20/;20;1];/21/;21;1];/22/;22;1];/23/;23;1];/24/;24;1];/25/;25;1];/26/;26;1];/27/;27;1];/28/;28;1];/29/;29;1];/30/;30;1];/31/;31;1] de $replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[$replaceText[/$splitText[2]/;/01/;janeiro;1];/02/;fevereiro;1];/03/;marÃ§o;1];/04/;abril;1];/05/;maio;1];/06/;junho;1];/07/;julho;1];/08/;agosto;1];/09/;setembro;1];/10/;outubro;1];/11/;novembro;1];/12/;dezembro;1] de $splitText[1]
$textSplit[$userJoined[$replaceText[$replaceText[$isNumber[$message[1]];true;$message[1];1];false;$findUser[$mentioned[1]];1]]-;-]`
]]
$thumbnail[$userAvatar[$findUser[$mentioned[1]]]]â€Š
$endif
$endif