# Astro: Reprodutor de música das estrelas!

Bem-vindo à Wiki do **Astro** no GitHub! Aqui você encontrará toda a documentação necessária para entender, contribuir e se manter atualizado sobre a plataforma.

## 🎵 O que é o Astro?

Astro é uma plataforma de streaming de música baseada na web, desenvolvida com **Spring Boot**, projetada para oferecer uma experiência musical personalizável e fluida. Com o Astro, os usuários podem:
- Ouvir suas músicas favoritas de diversas fontes.
- Criar playlists personalizadas.
- Descobrir novas músicas com base nas suas preferências.

<br>

## 🚀 Funcionalidades Principais

- **Playlists Personalizadas**: Organize sua biblioteca de música com suas próprias playlists.
- **Design Responsivo**: Desfrute do Astro em qualquer dispositivo com uma interface moderna e adaptável.
- **Controles de Música**: Facilmente reproduza, pause, avance ou ajuste o volume.

<br>

## 🔧 Como Começar

Para configurar o **Astro** no seu ambiente local, siga os passos abaixo:

### 1. Clonar o Repositório

```bash
git clone https://github.com/ohthias/astro.git
cd astro
```

### 2. Configurar Banco de Dados

O Astro utiliza um banco de dados **MySQL**. Certifique-se de que o MySQL esteja instalado e configure as credenciais no arquivo `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/astrodb
spring.datasource.username=user
spring.datasource.password=password
```

### 3. Instalar Dependências

Execute o seguinte comando para instalar as dependências:

```bash
./mvnw clean install
```

### 4. Executar o Projeto

Use o comando abaixo para iniciar a aplicação Spring Boot:

```bash
./mvnw spring-boot:run
```

O Astro estará acessível em `http://localhost:8080`.