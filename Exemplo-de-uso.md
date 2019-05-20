O sdk está disponível no [bintray jcenter](https://bintray.com/beta/#/casamagalhaes/panamah-java-sdk?tab=packages).

## Instalalação Gradle

É preciso indicar o bintray como repositório no **build.gradle** além da própria dependência:

```groovy
plugins {
    id 'java-library'
}

repositories {
    jcenter()
    maven {
        url  "https://casamagalhaes.bintray.com/panamah-sdk-java"
    }
}

dependencies {
    implementation 'br.com.casamagalhaes.panamah.sdk:panamah-sdk:0.1.0'
    testImplementation 'junit:junit:4.12'
}
```

## Instalação Maven

Siga as [instruções oficiais do bintray](https://bintray.com/beta/#/casamagalhaes/panamah-java-sdk/panamah-java-sdk?tab=overview)
para ativar um profile num settings.xml e assim conseguir resolver as dependências.

![https://imgur.com/8vwdoof](https://imgur.com/8vwdoof)

## Projetos de exemplo

[Aqui](https://github.com/casamagalhaes/panamah-sdk-samples)

## Configuração inicial

Para fazer uso do PanamahStream você precisa de uma instância válida do PanamahConfig.

Nesta instância deverá constar valores válidos para os seguintes parâmetros:

### env
### endereço do serviço
### id do assinante
### token de autorização
### caminho base
### chave

 