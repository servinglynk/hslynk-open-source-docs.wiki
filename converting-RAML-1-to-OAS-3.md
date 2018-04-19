refernce: https://github.com/mulesoft/oas-raml-converter/blob/master/README.md

1) clone the repo:
`cd ~/git`
`git clone https://github.com/mulesoft/oas-raml-converter.git`

2) build it:
`cd oas-raml-converter/`
`npm run build`

3) run it:
node ./lib/bin/converter.js --from RAML --to OAS30 ../client-consent-api/api-markup/api.1.0.raml > ../client-consent-api/api-markup/api.oas3

4) host it on swagger-ui or [swaggerhub](https://app.swaggerhub.com/apis/hslynk/client-consent/1.0.0)
https://app.swaggerhub.com/apis/hslynk/client-consent/1.0.0


