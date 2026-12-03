# LosPOOgramadores

Primero hay que clonar el repositorio con git:
```
https://github.com/barspinoz/LosPOOgramadores.git && cd LosPOOgramadores
```

Para compilar el proyecto en GNU+Linux/macOS:
```
javac -d out -sourcepath src $(find src -name "*.java")
```

Y para ejecutarlo:
```
java -cp out cine.main.SistemaCine
```
