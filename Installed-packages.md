## Description

All installed packages and their explanation.


#### Dependencies
_`@sentry`_ - Used for monitoring and error tracking.\
_`aws-sdk`_ - Component to work with aws features and services.\
_`bcryptjs`_ - Used to hash and validate user password.\
_`celebrate`_ - Used as a middleware to validate "put" and "post" routes body.\
_`class-transformer`_ - Adapt class to ignore certain columns like password.\
_`dayjs`_ - Date manipulation.\
_`dotenv`_ - For ".env" files to be accepted.\
_`express`_ - HTTP request and response method.\
_`express-async-errors`_ - Let the possibility to use a class to proccess error messages.\
_`handlebars`_ - Uses templates to generate HTML or other text formats.\
_`ioredis`_ - Redis components. (IMPORTANT: "ioredis" works better than "redis" to use with "rate-limiter-flexible" bcoz you can perform a "commandTimeout" that returns an error if there's no return after the initial connection. Otherwise, timeout will only work in the first try connection and will freeze requests to API if a command doesn't get any answers).\
_`jsonwebtoken`_ - Method to authenticate services in "rest". Divided by 3 parts: Headers, Payload and Signature.\
_`mime`_ - Get detailed information of an imported file.\
_`mongodb`_ - MongoDB components.\
_`multer`_ - Middleware destinable to import images. Will save the file inside a specified folder (e.g.: "tmp").\
_`nodemailer`_ - Creates a transporter for mail sending, making it more easy to work.\
_`pg`_ - PostgreSQL components.\
_`rate-limiter-flexible`_ - Protect API against "brute force" attacks.\
_`reflect-metadata`_ - Used for typeORM to parse decorators and use it to building sql queries.\
_`swagger-ui-express`_ - Documentation for API routes.\
_`tsyringe`_ - Dependencies injection.\
_`typeorm`_ - TypeORM to estabilish connection to DB.\
_`uuid`_ - Used to create unic IDs.\

----
#### DependenciesDev
_`eslint`_ - Estabilish code patterns.\
_`jest`_ - For tests.\
_`prettier`_ - To validate and correct code.\
_`supertest`_ - Used to emulate requests of express in jest.\
_`ts-jest`_ - Jest configuration for typescript.\
_`ts-node-dev`_ - To run server without stopping even with an error.\
_`typescript`_ - Typescript.\