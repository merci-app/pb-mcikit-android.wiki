# Instruções

O serviço que estávamos utilizando está sendo descontinuado e por isso estamos migrando para o `Package Cloud`

## Dependências:

1. Remover a referência ao repositório do `Bintray` no `build.gradle` do projeto
```groovy
  maven { url 'https://dl.bintray.com/merci-app/merci-kit-pernambucanas' }
```

2. Adicionar a referência ao repositório do `Package Cloud` no `build.gradle` do projeto
```groovy
  maven { url "https://packagecloud.io/priv/{KEY}/merci-app/merci-kit-pernambucanas/maven2" }
```

3. As dependências continuam as mesmas, porém será necessário somente mudar para versão **1.8.2**
```groovy
  implementation 'kit.merci:mci-kit:1.8.2'
  implementation 'kit.merci:mci-market-place:1.8.2'
  implementation 'kit.merci:mci-pay:1.8.2'
  implementation 'kit.merci:mci-withdraw:1.8.2'
```