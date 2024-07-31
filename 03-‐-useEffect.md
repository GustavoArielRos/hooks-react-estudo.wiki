#  useEffect

* da ara alterar DOM até requisições HTTP
* ele serve para controlar quantas vezes algo acontece

![image](https://github.com/user-attachments/assets/504b458c-da54-4fa3-bf54-326ba25f0514)


# Array de dependencias vazio no useEffect

* estrategia para usar o useEffect somente uma vez

![image](https://github.com/user-attachments/assets/c4abbdb9-5b10-4668-a426-8c56b9c19608)

# Array de dependencias do useEffect

* posso fazer toda vez que um state se alterar o useEffect ocorre

![image](https://github.com/user-attachments/assets/2b79b157-7f05-4d16-b18f-cc7853189ae7)

# Limpeza do useEffect

* alguns efeitos precisam desse efeito para o funcionamento
* o timeout que ao mudar de pagina pode continuar sendo executado, ai é necessário uma limpeza

![image](https://github.com/user-attachments/assets/ec977a68-4b5e-4f6d-a59b-1c4836843c6a)

* da forma abaixo eu crio algo infinito depois de 2 segundos

![image](https://github.com/user-attachments/assets/2a60154c-4f55-41d4-88ea-8f494284f085)

* porém se eu mudar de página o loop acaba e gera um erro no console(memory leak)
* por isso que tem ter o clearTimeout, quando mudar de página o loop vai se encerrar porque vai gerar esse return

![image](https://github.com/user-attachments/assets/adf46cd2-206f-44f5-8588-cd086a0f18d5)




