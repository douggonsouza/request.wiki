## **requested**

* version 1.0.0
* Trata a requisição para a identificação de parâmetros necessários ao roteamento e permite o carregamento do arquivo responsável desse roteamento.

### PROPRIEDADES

* protected static $usages

_Propriedade estática para o objeto usage ativo._

### MÉTODOS

* public static function usages(usagesInterface $usages = null): usagesInterface
> Defini o objeto variable a ser utilizado.

* public static function routing(): void
> Carrega arquivo configurado como responsável pelo roteamento da requisição.

* public function parameters(array $folders): self
> Executa a sequencia básica.
    
* public static function getUsages(): usagesInterface
> Expõe a propriedade usage.


