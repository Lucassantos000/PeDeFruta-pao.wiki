## Explicação do Arquivo de Configuração Personalizado

```nginx
server {
    listen 80;
    server_name localhost;

    server_tokens off;

    root /var/www/files;
    index index.html index.htm;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.pdf$ {
        root /var/www/files;
        allow all;
        expires 30d;
    }

    location ~ /\. {
        deny all;
    }
}
```

- .server {: Inicia a configuração do bloco de servidor para Nginx.

- .server_tokens off;  -> Isso desativa a exibição da versão do Nginx nas mensagens de erro e cabeçalhos de resposta.

- .listen 80;: Configura o Nginx para ouvir na porta 80, que é a porta padrão para HTTP.

- .server_name localhost;: Define o nome do servidor. Pode ser alterado para o nome de domínio ou IP do servidor.

- .root /var/www/files;: Define o diretório raiz onde o Nginx procurará os arquivos solicitados. Nesse caso, é /var/www/files.

- .index index.html index.htm;: Define os arquivos padrão a serem carregados quando uma solicitação é feita sem especificar um arquivo. Neste caso, index.html ou index.htm.

- .location / {: Configura o comportamento para todas as solicitações que não correspondem a outra diretiva location.

- .try_files $uri $uri/ =404;: Tenta servir o arquivo solicitado, ou o diretório, ou retorna um erro 404 se nenhum for encontrado.

- .location ~ \.pdf$ {: Configura o comportamento específico para arquivos que terminam com .pdf.

- .allow all;: Permite acesso a todos os arquivos .pdf.

- .expires 30d;: Configura o cache dos arquivos PDF por 30 dias no navegador do cliente.

- .location ~ /\. {: Bloqueia o acesso a arquivos ocultos (aqueles que começam com um ponto, como .htaccess), adicionando uma camada de segurança.

- .deny all;: Nega o acesso a qualquer solicitação que coincida com o location anterior.

## Como Restringir o Acesso para Mostrar Apenas PDFs:

Para garantir que apenas arquivos PDF sejam acessíveis e impedir que diretórios ou outros tipos de arquivos sejam visualizados, a configuração foi ajustada da seguinte maneira:

    Remover index index.html index.htm;: Isso impede que o Nginx sirva arquivos index.html ou index.htm como padrão.

    Usar try_files $uri =404;: Isso é configurado para que qualquer solicitação que não termine com .pdf retorne um erro 404, evitando a exibição de diretórios ou outros arquivos.

## Configuração Refinada para Mostrar Apenas PDFs

```nginx
nginx

server {
    listen 80;
    server_name localhost;

    root /var/www/files;

    location ~ \.pdf$ {
        try_files $uri =404;
        allow all;
        expires 30d;
    }

    location / {
        deny all;
    }

    location ~ /\. {
        deny all;
    }
}
```

- .location ~ \.pdf$ {: Serve arquivos PDF com as mesmas regras de antes.

- .location / {: Nega todas as outras solicitações que não terminam em .pdf.
