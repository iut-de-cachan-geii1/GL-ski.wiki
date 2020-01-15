Welcome to the GL-ski wiki!

# Formules pour vous aider avec le lancer

```c
energie = 0.5*masse*(
    (adversaire.x - moi.x)*(adversaire.x - moi.x)
    + 9.8*9.8/4.0
);

angle = atan( 
    (9.8/2.0)/(adversaire.x - moi.x)
    );
```

