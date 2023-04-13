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




🔎
#### [ESPECIFICAÇÃO FUNCIONAL](https://everisgroup.sharepoint.com/sites/CPFL-ProjetoModernizaoPP/Documentos%20compartidos/Forms/AllItems.aspx?ct=1674129895118&or=Teams%2DHL&ga=1&noAuthRedirect=1&OR=Teams%2DHL&CT=1675966514137&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiIyNy8yMzAxMDEwMDkxMyIsIkhhc0ZlZGVyYXRlZFVzZXIiOmZhbHNlfQ%3D%3D&id=%2Fsites%2FCPFL%2DProjetoModernizaoPP%2FDocumentos%20compartidos%2FGeneral%2F3%20%2D%20Execu%C3%A7%C3%A3o%2F1%20%2D%20Funcional%2F68%20%2D%20MT%20Migra%C3%A7%C3%A3o%20%20ACL&viewid=2f393e46%2Dbc93%2D424d%2D81ed%2Da26e5ea5fd2c)