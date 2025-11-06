# rn16-ngrok

criar uma conta em: https://ngrok.com

baixar e instalar o agent do ngrok

no terminal digite: ngrok authtoken (aqui colar o token gerado no site do ngrok)

num terminal diferente digite: php artisan serve --host=0.0.0.0 --port=8000

no terminal anterior digite: ngrok http 8000

vai aparecer o link: https://zonal-stuntingly-hulda.ngrok-free.dev -> http://localhost:8000 *este é meu link 


No projeto do react native, crie um arquivo chamado apiConfig.ts na raiz do projeto

Dentro do arquivo crie esta constante:
const API_BASE = "https://zonal-stuntingly-hulda.ngrok-free.dev";

Nos arquivos onde o axios faz as chamadas de end point, use essa constante e não a url local
