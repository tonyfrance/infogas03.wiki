Nessa pasta vamos ver um pouco sobre a linguagem C que foi a Linguagem utilizada na versão INFOGAS.C do nosso trabalho.

Vejamos,

A linguagem C criada inicialmente por Dennis M. Ritchie e Ken Thompson é inspirada na linguagem B de Thompson que era uma evolução da antiga linguagem BCPL. Nesse caso, a linguagem C é a segunda na linha evolutiva e a próxima da ideia progressiva de C se chamará, muito provavelmente, P.

C é uma ferramente na programação de qualquer que seja o tipo de sistema (Operacional, planilhas eletrônicas, processadores de texto e gráficos, gerenciadores e transmissores de banco de dados e outros.)

C foi desenhada para que o usuário possa planejar programas estruturados e modulares com a versatilidade de um programa legível e documentado. Realmente é uma ferramenta poderosa, portátil e que tem uma padronização dos compiladores existentes que a torna bem flexível.

Programas em C podem ser desenvolvidos em partes separadas por pessoas diferentes e depois fundidos formando um produto final,(como o exemplo do próprio trabalho INFOGAS que foi desenvolvido em partes e por pessoas diferentes e depois, fundido com as ferramentas excelentes do Github) o que significa que bibliotecas de funções podem ser criadas ou usadas sem realmente conhecer o código de cada uma delas.

Para se programar em C, é importante um conhecimento mínimo do Inglês, o que facilita e muito na hora de expor os algoritmos. Por exemplo, Para imprimir um texto na tela, uso o "Printf", mesmo sem nunca ter manuseado a linguagem C, ao saber inglês terei a noção que o "printf", pela tradução da palavra, é para mostrar na tela. Essas analogias com conhecimentos ajuda muito na hora de escrever e ler os códigos.

Existem plataformas que se pode baixar para o treinamento de programação em C. Nessas plataformas, podemos escrever os códigos, compilá-los, e executar os programas que criamos. Algumas plataformas são bem acessíveis e versáteis, que chegam a funcionar sem o uso da internet. 
Eu, Silas, particularmente, utilizo o programa "DEV C++", mas possui um bem conhecido também que é o "CodeBlocks".
Se você estiver interessado em programar em C, pode baixar um desses e divirta-se.

No nosso programa INFOGAS.C, utilizamos os seguintes códigos:

-include stdio.h

-include stdlib.h

os includes são as bibliotecas usadas.

int main(void)

  float t,temp,n,hi,h,hn,mini,min,minn,cmt,gn,g,gc,odo,odon,odoi,i,s,km,cof;

  char ab;

 *t= temp=tempo;

 *n= numero de paradas;

 *h= hora de final de viagem;

 *hn= hora em que acontece a parada;

 *hi= hora de início de viagem;

 *mini= minutos de início de viagem;

 *min= minutos finais de viagem;

 *minn= minutos em que acontece a parada;

 *cmt= consumo total de gasolina usada na viagem;

 *gn= gasolina abestecida na parada;


 *g= gasolina inicial da viagem;

 *gc= gasolina consumida em um trecho;

 *odo= valor do odômetro no final da viagem;

 *odon= O valor do odômetro ao chegar em cada parada;

 *odoi= O valor do odômetro no início da viagem;

 *i= variável intermediária;

 *s= espaço;

 *km= kilometro;

 *cof= consumo medio final;

Usamos algumas funções como o "Printf- imprimir na tela"

e o "Scanf- utilizado para ler um código digitado pelo usuário e atribuí-lo à uma variável."

EX:

 printf("Parada %.1f:\n",i+1);

 printf("Que horas são?\n");

 scanf("%f:%f",&h,&min);

 printf("Valor atual do odômetro?\n");

 scanf("%f",&odo);

 printf("Volume do tanque de combustível?\n");

 scanf("%f", &g);

 printf("Foram abastecidos quantos litros de gasolina? \n");

 scanf("%f", &gc);

 t=(min-minn)/60;

 esse "\n" é usado para pular uma linha na hora de imprimir na tela.

Se abrires nosso código poderá se aprofundar mais e perceber como usamos as operações.
