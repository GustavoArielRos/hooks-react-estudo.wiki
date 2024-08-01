# useImperativeHandle

* a ideia é a lógica ficar dentro do componente e expõe somente o necessário para o componente pai
* melhora o controle expondo somente os métodos que são para o externo

* nesse caso HookUseImperativeHandle("componentRef") --> SomeComponent(UseImperativeHandle) --> SomeComponent(localInputRef) -->  SomeComponent(input(localInputRef)) --> SomeComponent(ref) --> HookUseImperativeHandle(SomeComponent(ref))

* basicamente é isso, construir de uma forma que a lógica(método/s) fique no componente filho e que essa lógica seja chamada até chegar ao componente pai

![image](https://github.com/user-attachments/assets/870d16ba-b111-4d7b-bed0-99c96225b840)

![image](https://github.com/user-attachments/assets/c7242dd3-6754-4bcc-b381-bc9076790d89)
