**connec**

Esta é uma tabela contem informações da localização do(s) hidrômetro(s) e a única posição geográfica dos mesmos.

> Basicamente um ramal de água ligado a rede secundária pode possuir um ou mais hidrômetros associados a extremidade do mesmo e esta tabela indica o ponto geográfico e atributos da localização deste(s) hidrômetro(s). 

> Em resumo mesmo que na extremidade do ramal exista por exemplo 10 ligações de água (hidrômetros), estas estão todas associadas a um único ponto.


| Coluna | Tipo | Descricão |
| :---: |:---:| :--- |
|connec_id |varchar DEFAULT autonumeric NOT NULL |identificador do nó da extremidade do ramal onde estão associados os hidrômetros | 
|arc_id|varchar(16) |identificador do trecho de rede ao qual o hidrômetro está conectado |
|descricao |character varying(250) | descrição do indicador |