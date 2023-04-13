![cópia-banner-com logos](https://user-images.githubusercontent.com/124386955/217047565-a1d57d76-213f-4bda-ae65-3525348371dd.png)


## 1.2 Escolher Serviço)

*O frontend irá selecionar o serviço que deseja realizar, neste caso será alimentado o json com a informação: "cd_Classificacao":68*

## 1.3 Dados da Unidade Consumidora 

*=> E na sequência consulta o numero de instalação no endpoint (/api/instalacao/numero/{numeroInstalacao}):*

![image](https://user-images.githubusercontent.com/124386955/231788101-2cd904cb-0254-44b6-8462-31becd2833ae.png)

*Iremos informar os dados do cliente, iniciando pelo endpoint (/api/parceironegocio/consultar/{documento}/{tipodocumento}) para validar o tipo de documento e se o mesmo está válido*

![image](https://user-images.githubusercontent.com/124386955/231788203-d8a33a11-f879-4033-99da-1b543f189cae.png)

*Posteriormente iremos validar a atividade econômica no endpoint (/api/criarprojeto/consultaratividadeeconomica)*

![image](https://user-images.githubusercontent.com/124386955/231788298-a45e6871-1bda-4498-8874-7572fbf0831a.png)

*E na sequência sua natureza jurídica no endpoint (/api/criarprojeto/consultarnaturezajuridica)*

![image](https://user-images.githubusercontent.com/124386955/231788408-3649569f-429e-4d00-b7f5-a0ccb1fc17c6.png)

*Posteriormente iremos verificar o cep no endpoint (api/internal/getendereco/{cep})*
![image](https://user-images.githubusercontent.com/124386955/231788565-cbba4c3f-323b-49bc-a7ae-12e78fa8518e.png)


## 1.4 Dados Atuais de Tarifa e Demanda 

*Será informado a tarifa e a demanda  contratada*

## 1.5 Dados de adesão na CCEE: 

*Nessa etapa deve-se permitir a inclusão somente de pessoas jurídicas*

## 1.6 Padrão de medição 

*No momento de validar aprovação prévia do projeto devemos validar os dados de medição que serão utilizados, no endpoint: *
*(/api/criarprojeto/consultartipodemedicao?codigoPadrao={codigoPadrao}&tensaoMedicao={tensaoMedicao}&capacidadeTransformacao={capacidadeTransformacao})*

![image](https://user-images.githubusercontent.com/124386955/231789130-3983046d-d243-45b4-bb7d-c8bf3007052c.png)

*Nesse momento será apresentado a tela para confirmação do pedido que irá realizar posts nos endpoints: (/api/criarProjeto/validarprojeto)*

![image](https://user-images.githubusercontent.com/124386955/231789226-0ba37174-d724-4a8b-9c0a-03d5eb1c8a41.png)

*Depois iremos bater no endpoint (/api/criarprojeto)*
![image](https://user-images.githubusercontent.com/124386955/231789327-826ba31f-e73a-421e-963b-1574f44aaf1d.png)


## 1.7 Anexar arquivos 

*Nesta etapa devemos anexar os arquivos (/api/arquivos/salvararquivo) solicitados na EF, conforme os prints*


![image](https://user-images.githubusercontent.com/124386955/231789625-d6413298-fd9f-48a8-a791-0f221b656edb.png)

![image](https://user-images.githubusercontent.com/124386955/231789650-0ee19f24-93f7-4ab0-9c4c-5962aa5e9abf.png)

![image](https://user-images.githubusercontent.com/124386955/231789685-0690fb88-4cc1-4760-9005-bd238717a7f7.png)

![image](https://user-images.githubusercontent.com/124386955/231789722-d9567975-2251-4815-aa6b-c0457be3ee14.png)

![image](https://user-images.githubusercontent.com/124386955/231789749-4ae1a99d-a9ab-4820-82af-8df2c9467e77.png)

![image](https://user-images.githubusercontent.com/124386955/231789776-f9720165-5a23-41f8-bcde-a6161e776012.png)

*Após os anexos serem adicionados, devemos finalizar o projeto no endpoint (/api/finalizarprojeto?codigoProjeto={codigoProjeto})*

![image](https://user-images.githubusercontent.com/124386955/231789858-92d2d8a5-b29e-4fb7-8364-b02b43528385.png)



### Clique para Expandir Lista JSON
<details><summary>Expandir</summary>
<p>


```
{
    "cd_Uc": "140",
    "cd_Classificacao": 68,
    "cd_Classe": 1,
    "id_Subclasse": 1,
	"id_Finalidade_Uso": 1,
    "ds_Titulo": "Teste criar projeto 68",    
    "Vl_Trafo": 300,
    "Vl_Demanda": 250,
	"Email_Profissional_Responsavel": "teste@teste.com",
    "enderecoInstalacao": {
        "nr_Cep": "14080470",
        "nm_Logradouro": "R VICENTE GOLFETO",
        "nm_Bairro": "JD NOVA ALIANCA",
        "nr_Imovel": "363",
        "ds_Localizacao": "Urbano",
        "cd_Aer": "CAM001",
        "cd_Segmento": 5,
        "cd_Logradouro": 824038,
        "cd_Bairro": 69711,
        "cd_Municipio": 3543402
    },
    "enderecoCorrespondencia": {
        "nr_Cep": "14080470",
        "nm_Logradouro": "R VICENTE GOLFETO",
        "nm_Bairro": "JD NOVA ALIANCA",
        "nr_Imovel": "363",
        "ds_Localizacao": "Urbano",
        "cd_Aer": "CAM001",
        "cd_Segmento": 5,
        "cd_Logradouro": 824038,
        "cd_Bairro": 69711,
        "cd_Municipio": 3543402
    },
	"contratoFornecimento": {
		"cd_Opcao_Tarifaria": 4,
		"vl_Demanda_Contratada": 80
	},
	"dadosCcEe": {
		"razao_Social": "BENINCASA INDUSTRIES LTDA",
		"cnpj": "12345678000123",
		"cd_Do_Ativo_Ccee": "ABC123"
	},
	"projetoDadosTecnicos": {
		"cd_padrao": 1,
		"qnt_uni_cons_subestacao": 5,
		"nm_shop_cond": "Iguatemi",
		"fg_possui_cont_demanda": false,
		"altura_caixa_medicao": 1,
		"largura_caixa_medicao": 1,
		"profund_caixa_medicao": 1,
		"vl_Tensao_Medicao": "220/380V",
		"vl_Tipo_Medicao": "BT Direta"
	  },
    "contatoComercial": {
        "nome": "ANDRÉ",
		"sobrenome": "MUNIZ",
		"email": "andremuniz@gmail.com",
		"cpf": "210.497.288-40",
		"telefone": "(19) 3945-3652",
		"celular": "(19) 99352-4367"
    },
	"representanteTi": {
		"nome": "Rep TI",
		"sobrenome": "SNOME",
		"email": "repti@gmail.com",
		"telefone": "(19) 3945-3652",
		"celular": "",
		"cpf": "05917299897"
	},
	"representanteManutencao": {
		"nome": "REP MANUT",
		"sobrenome": "S NOME",
		"email": "repmanut@gmail.com",
		"telefone": "(19) 3945-3652",
		"celular": "(19) 99352-4367",
		"cpf": "58246983920"
	},
	"representanteLegal": {
		"nome": "REP LEGAL",
		"sobrenoNome": "SOBRE N",
		"dataNascimento": "2000-10-06",
		"email": "replegal@gmail.com",
		"cpf": "44275285891",
		"rg": "647563454"
	},
	"testemunhas": [
		{      
		  "nome": "LARISSA",
		  "sobrenome": "JIMENA PERINI",
		  "documento": "46742848642",
		  "dtNascimento": "01/01/1990",
		  "email": "perine.jimena@gmail.com",
		  "telefone": "(19)38476534",
		  "celular": "(19)982346543"
		},
		{      
		  "nome": "MARINA",
		  "sobrenome": "FRANCISCO SANTOS",
		  "documento": "05842638304",
		  "dtNascimento": "01/01/1990",
		  "email": "perine.jimena@gmail.com",
		  "telefone": "(19)38476534",
		  "celular": "(19)982346543",
		  "cpf": "31125532505"
		}
	],
    "projetoInformacoesAdicionais": {
        "latitude": "-11.11",
        "longitude": "-11.11",
        "inscricaoEstadual": "4534534535",
        "fg_Altera_Carga_Consumo": true,
        "fg_Distancia_Rede_150_Metros": true,
        "cd_Categoria_Existente": 1,
        "cd_Categoria_Cadastrada": 1,
        "cd_Categoria_Escolhida": 1,
        "Id_Finalidade_Solic": 21
    },
    "cliente": {
        "tipoPessoa": 2,
        "nomeCompletoCliente": "Jose Silva 2",
        "nomeCliente": "Jose",
        "sobrenomeCliente": "Silva",
        "cpf": "24939436519",
        "cnpj": "",
        "dataNascimento": "1990-09-06T18:39:35.502Z",
        "telefone": "19983765345",
        "celular": "19998376546",
        "email": "teste@teste.com",
        "clienteNumeroPN": "715245676",
        "rg": "479942870"
    }
}
```

</p>
</details>


🔎
#### [ESPECIFICAÇÃO FUNCIONAL](https://everisgroup.sharepoint.com/sites/CPFL-ProjetoModernizaoPP/Documentos%20compartidos/Forms/AllItems.aspx?ct=1674129895118&or=Teams%2DHL&ga=1&noAuthRedirect=1&OR=Teams%2DHL&CT=1675966514137&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiIyNy8yMzAxMDEwMDkxMyIsIkhhc0ZlZGVyYXRlZFVzZXIiOmZhbHNlfQ%3D%3D&id=%2Fsites%2FCPFL%2DProjetoModernizaoPP%2FDocumentos%20compartidos%2FGeneral%2F3%20%2D%20Execu%C3%A7%C3%A3o%2F1%20%2D%20Funcional%2F68%20%2D%20MT%20Migra%C3%A7%C3%A3o%20%20ACL&viewid=2f393e46%2Dbc93%2D424d%2D81ed%2Da26e5ea5fd2c)