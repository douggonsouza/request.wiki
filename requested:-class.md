> version 1.0.0

* _Trata a requisição para a identificação de parâmetros necessários ao roteamento e permite o carregamento do arquivo responsável desse roteamento._
* _Implementa a interface usagesInterface_

### MÉTODOS

> usages(usagesInterface = null): usagesInterface (static)

* _Defini o objeto 'usage' a ser utilizado._

> routing(usagesInterface = null): void (static)

* _Carrega arquivo configurado como responsável pelo roteamento da requisição._

> parameters(array): self

* _Obrigatória na interface essa função executa a sequencia básica._
    
> getUsages(): usagesInterface (static)

* _Expõe a propriedade usage._


