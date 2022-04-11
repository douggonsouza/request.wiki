## **requested**

* version 1.0.0

_Trata a requisição para a identificação de parâmetros necessários ao roteamento e permite o carregamento do arquivo responsável desse roteamento._

### PROPRIEDADES

* protected static $usages

_Propriedade estática para o objeto 'usage' ativo._

### MÉTODOS

* public static function usages(usagesInterface $usages = null): usagesInterface

_Defini o objeto 'usage' a ser utilizado._

* public static function routing(): void

_Carrega arquivo configurado como responsável pelo roteamento da requisição._

* public function parameters(array $folders): self

_Obrigatória na interface essa função executa a sequencia básica._
    
* public static function getUsages(): usagesInterface

_Expõe a propriedade usage._


