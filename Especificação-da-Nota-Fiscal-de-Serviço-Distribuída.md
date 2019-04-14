# Especificação da Nota Fiscal de Serviço Distribuída v1.0

**Legenda para a tabela:**

| Sigla 	| Informação  	| Explicação                                                               	|
|-------	|-------------	|--------------------------------------------------------------------------	|
| O.C    	| Ocorrência  	| Número de vezes que pode ser apresentada                                 	|
| Ob    	| Obrigatório 	| Obrigatoriedade de preenchimento                                         	|
| N     	| Tipo        	| Tipo número                                                              	|
| C     	| Tipo        	| Tipo caracteres                                                          	|
| DT    	| Tipo        	| Tipo Data/Hora                                                           	|
| D     	| Tipo        	| Tipo Data                                                                	|
| Tam   	| Tamanho     	| Quantidade máxima de caracteres ou precisão numérica, a depender do tipo 	|

## Dados submetidos On-Chain:

### Dados de ocorrência única pertencentes a um endereço público:

#### Identificação do Prestador do Serviço:

| Informação                   	| O.C 	| Descrição                                                                                                             	| Ob 	| Tip 	| Tam 	|
|------------------------------	|-----	|-----------------------------------------------------------------------------------------------------------------------	|----	|-----	|-----	|
| razao         	| 1-1 	| Razão Social do prestador do serviço                                                                                  	| S  	| C   	| 150 	|
| fantasia        	| 0-1 	| Nome Fantasia do prestador do serviço                                                                                 	| N  	| C   	| 60  	|
| logEnd            	| 1-1 	| Tipo e nome do logradouro (Av.., Rua..., ...)                                                                         	| S  	| C   	| 125 	|
| numEnd      	| 1-1 	| Número do imóvel                                                                                                      	| S  	| C   	| 10  	|
| compEnd 	| 0-1 	| Complemento do endereço do prestador                                                                                  	| N  	| C   	| 60  	|
| bairroEnd              	| 1-1 	| Bairro do prestador                                                                                                   	| S  	| C   	| 60  	|
| cidadeEnd              	| 1-1 	| Código do município do estabelecimento prestador do serviço (Tabela do IBGE)                                          	| S  	| N   	| 7   	|
| estadoEnd                  	| 1-1 	| Sigla da unidade da federação do prestador                                                                            	| S  	| C   	| 2   	|
| paisEnd                	| 0-1 	| Código do país onde o tomador está estabelecido (Tabela do BACEN). Preencher somente se CidadePrestador igual 9999999 	| N  	| N   	| 4   	|
| cepEnd                 	| 1-1 	| Número do CEP                                                                                                         	| S  	| C   	| 8   	|
| email               	| 0-1 	| E-mail do prestador                                                                                                   	| N  	| C   	| 80  	|
| tel            	| 0-1 	| Número do telefone do prestador                                                                                       	| N  	| C   	| 20  	|
| tipoId            	| 1-1 	| 1 - Para CPF, 2 - Para CNPJ                                                                            	| S  	| C   	| 1  	|
| id            	| 1-1 	| Número do CPF/CNPJ do Prestador do Serviço                                                                            	| S  	| C   	| 14  	|
| endBlock            	| 1-1 	| Endereço Público da Empresa no Sistema para emissão de NFSD                                                                            	| S  	| C   	| 38  	|

```
{
  "json": {
    "razao": "",
    "fantasia": "",
    "tipoId": "",
    "id": "",
    "logEnd": "",
    "numEnd": "",
    "compEnd": "",
    "bairroEnd": "",
    "cidadeEnd": "",
    "estadoEnd": "",
    "paisEnd": "",
    "cepEndereco": "",
    "email": "",
    "tel": "",
    "endBlock": ""
  }
}
```


### Dados por emissão da NFSD:

| Informação | O.C | Descrição | Ob | Tip | Tam |
|---------------------|-----|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----|-----|------|
| MunicipioIncidencia | 1-1 | Código do município onde é a incidência do imposto e que coletará o ISS | N | N | 7 |
| ValorServicos | 1-1 | Valor dos serviços em R$ | S | N | 15,2 |
| BaseCalculo | 1-1 | (ValorServicos – ValorDeducoes – DescontoIncondicionado) | S | N | 15,2 |
| ItemListaServico | 1-1 | Código do serviço prestado Item da LC 116/2003 | S | C | 5 |
| ExigibilidadeISS | 1-1 | 1 - Exigível; 2 - Não incidência; 3 - Isenção; 4 - Exportação; 5 - Imunidade; 6 - Exigibilidade Suspensa por Decisão Judicial; 7 - Exigibilidade Suspensa por Processo Administrativo | S | N | 2 |
| ValorIss | 0-1 | Valor do ISS devido em R$ | N | N | 15,2 |

`[MunicipioIncidencia, ValorServicos, BaseCalculo, ItemListaServico, ExigibilidadeISS, ValorIss]`


## Dados submetidos Off-Chain:

```
{
  json: {
          emissor: addr,
          prestacao: {
            competencia: '',
            baseCalculo: '',
            aliqServicos: '',
            valIss: '',
            valLiquiNfse: '',
            valServicos: '',
            valDeducoes: '',
            issRetido: '',
            itemLista: '',
            discriminacao: '',
            codTributMunicipio: '',
            exigibilidadeISS: '',
            simplesNacional: '',
            incentivoFiscal: '',
            respRetencao: '',
            valPis: '',
            valCofins: '',
            valInss: '',
            valIr: '',
            valCsll: '',
            outrasRetencoes: '',
            valtotalTributos: '',
            descontoIncond: '',
            descontoCond: '',
            codCnae: '',,
            codNBS: '',
            numProcesso: '',
            regimeEspTribut: '',
          },
          tomador: {
            id: '',
            nif: '',
            nomeRazao: '',
            logEnd: '',
            numEnd: '',
            compEnd: '',
            bairroEnd: '',
            cidadeEnd: '',
            estadoEnd: '',
            paisEnd: '',
            cepEnd: '',
            email: '',
            tel: '',
          },
          constCivil: {
            codObra: '',
            art: '',
          },
        },
  }
```

### Valores da NFS-e:

| Informação       	| O.C 	| Descrição                                                                                                                                                     	| Ob 	| Tip 	| Tam  	|
|------------------	|-----	|---------------------------------------------------------------------------------------------------------------------------------------------------------------	|----	|-----	|------	|
| BaseCalculo      	| 1-1 	| (ValorServicos – ValorDeducoes – DescontoIncondicionado)                                                                                                      	| S  	| N   	| 15,2 	|
| AliquotaServicos 	| 0-1 	| Alíquota do serviço prestado.                                                                                                                                 	| N  	| N   	| 4,2  	|
| ValorIss         	| 0-1 	| Valor do ISS devido em R$                                                                                                                                     	| N  	| N   	| 15,2 	|
| ValorLiquidoNfse 	| 0-1 	| (ValorServicos - ValorPIS – ValorCOFINS – ValorINSS – ValorIR – ValorCSLL – OutrasRetençoes – ValorISSRetido – DescontoIncondicionado – DescontoCondicionado) 	| N  	| N   	| 15,2 	|

### Identificação da Prestação do Serviço:

| Informação                	| O.C 	| Descrição                                                                                                                                                                                  	| Ob 	| Tip 	| Tam  	|
|---------------------------	|-----	|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|----	|-----	|------	|
| Emissor               	| 1-1 	| Endereço Público da Empresa que está emitindo a nota                                                                                                                                          	| S  	| C   	| 38    	|
| Competencia               	| 1-1 	| Dia, mês e ano da prestação de serviço (AAAAMMDD)                                                                                                                                          	| S  	| D   	| 0    	|
| ValorServicos             	| 1-1 	| Valor dos serviços em R$                                                                                                                                                                   	| S  	| N   	| 15,2 	|
| ValorDeducoes             	| 0-1 	| Valor das deduções para Redução da Base de Cálculo em R$                                                                                                                                   	| N  	| N   	| 15,2 	|
| ValorPis                  	| 0-1 	| Valor da retenção do PIS em R$ Informação declaratória                                                                                                                                     	| N  	| N   	| 15,2 	|
| ValorCofins               	| 0-1 	| Valor da retenção do CONFINS em R$ Informação declaratória                                                                                                                                 	| N  	| N   	| 15,2 	|
| ValorInss                 	| 0-1 	| Valor da retenção do INSS em R$ Informação declaratória                                                                                                                                    	| N  	| N   	| 15,2 	|
| ValorIr                   	| 0-1 	| Valor da retenção do IR em R$ Informação declaratória                                                                                                                                      	| N  	| N   	| 15,2 	|
| ValorCsll                 	| 0-1 	| Valor da retenção do CSLL em R$ Informação declaratória                                                                                                                                    	| N  	| N   	| 15,2 	|
| OutrasRetencoes           	| 0-1 	| Outras retenções na Fonte. Informação declaratória                                                                                                                                         	| N  	| N   	| 15,2 	|
| ValTotTributos            	| 0-1 	| Valor total aproximado dos tributos federais, estaduais e municipais, em conformidade com o artigo 1o da Lei no 12.741/2012                                                                	| N  	| N   	| 15,2 	|
| ValorIss                  	| 0-1 	| Valor do ISS devido em R$                                                                                                                                                                  	| N  	| N   	| 15,2 	|
| Alíquota                  	| 0-1 	| Alíquota do serviço prestado                                                                                                                                                               	| N  	| N   	| 15,2 	|
| DescontoIncondicionado    	| 0-1 	| Valor do desconto incondicionado                                                                                                                                                           	| N  	| N   	| 15,2 	|
| DescontoCondicionado      	| 0-1 	| Valor do desconto condicionado                                                                                                                                                             	| N  	| N   	| 15,2 	|
| IssRetido                 	| 1-1 	| 1 – Sim; 2 – Não                                                                                                                                                                           	| S  	| N   	| 1    	|
| ResponsavelRetencao       	| 0-1 	| Informado somente se IssRetido igual a “1 – Sim” A opção “2 – Intermediário” somente poderá ser selecionada se “CpfCnpjIntermediario” informado. 1 – Tomador; 2 – Intermediário            	| N  	| N   	| 1    	|
| ItemListaServico          	| 1-1 	| Código do serviço prestado Item da LC 116/2003                                                                                                                                             	| S  	| C   	| 5    	|
| CodigoCnae                	| 0-1 	| CNAE                                                                                                                                                                                       	| N  	| N   	| 7    	|
| CodigoTributacaoMunicípio 	| 0-1 	| Código do serviço prestado próprio do município                                                                                                                                            	| N  	| C   	| 20   	|
| CodigoNBS                 	| 0-1 	| Código NBS                                                                                                                                                                                 	| N  	| C   	| 9    	|
| Discriminacao             	| 1-1 	| Discriminação dos serviços                                                                                                                                                                 	| S  	| C   	| 2000 	|
| MunicipioPrestacaoServico 	| 1-1 	| Código do município onde o serviço foi prestado (tabela do IBGE), se exterior colocar 9999999                                                                                              	| S  	| N   	| 7    	|
| PaisPrestacaoServico      	| 0-1 	| Código do país onde o serviço foi prestado (Tabela do BACEN). Preencher somente se MunicipioPrestacaoServico igual 9999999                                                                 	| N  	| N   	| 4    	|
| ExigibilidadeISS          	| 1-1 	| 1 - Exigível; 2 - Não incidência; 3 - Isenção; 4 - Exportação; 5 - Imunidade; 6 - Exigibilidade Suspensa por Decisão Judicial; 7 - Exigibilidade Suspensa por Processo Administrativo      	| S  	| N   	| 2    	|
| MunicipioIncidencia       	| 0-1 	| Código do município onde é a incidência do imposto (Tabela do IBGE)                                                                                                                        	| N  	| N   	| 7    	|
| NumeroProcesso            	| 0-1 	| Número do processo judicial ou administrativo de suspensão da exigibilidade. Obrigatório e informado somente quando declarada a suspensão da exigibilidade do tributo                      	| N  	| C   	| 30   	|
| RegimeEspecialTributacao  	| 0-1 	| 1 – Microempresa Municipal; 2 – Estimativa; 3 – Sociedade de Profissionais; 4 – Cooperativa; 5 – Microempresário Individual (MEI); 6 – Microempresário e Empresa de Pequeno Porte (ME EPP) 	| N  	| N   	| 2    	|
| OptanteSimplesNacional    	| 1-1 	| 1 – Sim; 2 – Não                                                                                                                                                                           	| S  	| N   	| 1    	|
| IncentivoFiscal           	| 1-1 	| 1 – Sim; 2 – Não                                                                                                                                                                           	| S  	| N   	| 1    	|

### Identificação do Tomador do Serviço:

| Informação                 	| O.C 	| Descrição                                                                                                           	| Ob 	| Tip 	| Tam 	|
|----------------------------	|-----	|---------------------------------------------------------------------------------------------------------------------	|----	|-----	|-----	|
| CpfCnpjTomador             	| 0-1 	| CPF/CNPJ do tomador do serviço. Obrigatório para CNPJ                                                               	| N  	| C   	| 14  	|
| InscricaoMunicipalTomador  	| 0-1 	| Este elemento só deverá ser preenchido para tomadores cadastrados no município.                                     	| N  	| C   	| 15  	|
| NifTomador                 	| 0-1 	| Este elemento só deverá ser preenchido para tomadores não residentes no Brasil                                      	| N  	| C   	| 40  	|
| RazaoSocialTomador         	| 0-1 	| Nome / Razão Social do tomador                                                                                      	| N  	| C   	| 150 	|
| EnderecoTomador            	| 0-1 	| Tipo e nome do logradouro (Av.., Rua..., ...)                                                                       	| N  	| C   	| 125 	|
| NumeroEnderecoTomador      	| 0-1 	| Número do Imóvel                                                                                                    	| N  	| C   	| 10  	|
| ComplementoEnderecoTomador 	| 0-1 	| Complemento do endereço do tomador                                                                                  	| N  	| C   	| 60  	|
| BairroTomador              	| 0-1 	| Bairro do tomador                                                                                                   	| N  	| C   	| 60  	|
| CidadeTomador              	| 0-1 	| Código do município onde o tomador está estabelecido (Tabela do IBGE)                                               	| N  	| N   	| 7   	|
| UFTomador                  	| 0-1 	| Sigla da unidade da federação do tomador                                                                            	| N  	| C   	| 2   	|
| PaisTomador                	| 0-1 	| Código do país onde o tomador está estabelecido (Tabela do BACEN). Preencher somente se CidadeTomador igual 9999999 	| N  	| N   	| 4   	|
| CepTomador                 	| 0-1 	| Número do CEP                                                                                                       	| N  	| C   	| 8   	|
| EmailTomador               	| 0-1 	| E-mail do tomador                                                                                                   	| N  	| C   	| 80  	|
| TelefoneTomador            	| 0-1 	| Número do telefone do tomador                                                                                       	| N  	| C   	| 20  	|

### Identificação do Intermediário do Serviço:

| Informação                      	| O.C 	| Descrição                                                                   	| Ob 	| Tip 	| Tam 	|
|---------------------------------	|-----	|-----------------------------------------------------------------------------	|----	|-----	|-----	|
| CpfCnpjIntermediario            	| 0-1 	| Número do CPF/CNPJ do intermediário do serviço                              	| N  	| C   	| 14  	|
| InscricaoMunicipalIntermediario 	| 0-1 	| Número da inscrição municipal do intermediário do serviço                   	| N  	| C   	| 15  	|
| RazaoSocialIntermediario        	| 0-1 	| Nome ou Razão Social de intermediário do serviço                            	| N  	| C   	| 150 	|
| CidadeIntermediario             	| 0-1 	| Código do município onde o intermediário está estabelecido (Tabela do IBGE) 	| N  	| N   	| 7   	|

### Detalhamento Específico da Construção Civil:

| Informação   	| O.C 	| Descrição                                     	| Ob 	| Tip 	| Tam 	|
|--------------	|-----	|-----------------------------------------------	|----	|-----	|-----	|
| CodigodaObra 	| 0-1 	| Número da matricula CEI da obra ou da empresa 	| N  	| C   	| 30  	|
| Art          	| 0-1 	| Número da ART                                 	| N  	| C   	| 30  	|

## Dados extraídos da Blockchain que complementam a NFSD:

| Informação            		| Descrição                                                                                        	
|-----------------------		|--------------------------------------------------------------------------------------------------	
| NumeroNFSD           		    | Diz respeito à identificação única da transação na Blockchain que originou a nota.                
| NumeroBlocoNFSD           	| Diz respeito ao número do bloco onde a transação foi incluída. 
| DataEmissaoNFSD       		| Data/Hora da emissão da NFS-e (AAAA-MM-DDTHH:mm:ss), segundo consta na Blockchain.
| AssinaturaPrestador           | Assinatura digital com a chave privada associada ao endereço público que identifica o prestador.                                                   

---------------------------------------------------------------