# **REQUEST**

* Tratamento da requisição e coleta de parâmetros para o roteamento.

## **requested**

* version 1.0.0
* Trata a requisição para a identificação de parâmetros necessários ao roteamento

### PROPRIEDADES

* protected static $usages
Propriedade estática

### MÉTODOS

* public static function usages(usagesInterface $usages = null): usagesInterface
Defini o objeto variable a ser utilizado 

* public static function routing(): void

* public function parameters(array $folders): self
Executa a sequencia básica
    
* public static function getUsages(): usagesInterface
Expõe a propriedade usage.

* public static function setUsages(usagesInterface $usages): void
Preenche a propriedade usage.

