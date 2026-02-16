# API-para-moto-t-xi
Etapa API M.T

openapi: 3.0.0
info:
  title: Moto Táxi API
  version: 1.0.0
  description: |
    API para aplicativo de moto táxi.
    Utilizada por:
    - App Passageiro
    - App Administrativo
servers:
  - url: https://api.suaempresa.com
    description: Servidor de produção (exemplo)
  - url: https://sandbox.suaempresa.com
    description: Servidor de sandbox (exemplo)

paths:
  /health:
    get:
      summary: Health check
      description: Verifica se a API está no ar.
      responses:
        '200':
          description: API está saudável
          content:
            application/json:
              schema:
                type: object
                properties:
                  status:
                    type: string
                    example: ok

  /auth/register:
    post:
      summary: Cadastro de usuário
      description: |
        Cadastra um novo usuário. O campo `role` define se o usuário
        é passageiro ou admin.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RegisterRequest'
      responses:
        '201':
          description: Usuário criado com sucesso
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AuthResponse'
        '400':
          description: Erro de validação

  /auth/login:
    post:
      summary: Login
      description: Retorna um token de acesso (JWT, por exemplo).
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/LoginRequest'
      responses:
        '200':
          description: Login efetuado
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AuthResponse'
        '401':
          description: Credenciais inválidas

  /rides:
    post:
      summary: Criar corrida (Passageiro)
      description: Cria uma nova corrida para o passageiro logado.
      security:
        - bearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateRideRequest'
      responses:
        '201':
          description: Corrida criada
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Ride'
        '401':
          description: Não autorizado

    get:
      summary: Listar corridas do usuário (Passageiro ou Admin)
      description: |
        - Passageiro: lista corridas do próprio usuário.
        - Admin: pode aplicar filtros adicionais (ex.: por mototaxista, status).
      security:
        - bearerAuth: []
      parameters:
        - in: query
          name: status
          schema:
            type: string
            enum: [requested, accepted, in_progress, completed, cancelled]
          description: Filtrar por status (mais usado pelo admin).
      responses:
        '200':
          description: Lista de corridas
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Ride'
        '401':
          description: Não autorizado

  /rides/{rideId}:
    get:
      summary: Detalhes da corrida
      description: Retorna informações de uma corrida específica.
      security:
        - bearerAuth: []
      parameters:
        - in: path
          name: rideId
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Detalhes da corrida
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Ride'
        '404':
          description: Corrida não encontrada

    patch:
      summary: Atualizar status da corrida (Admin)
      description: |
        Permite que o admin atualize o status de uma corrida (ex.: de
        `requested` para `accepted`, `in_progress`, etc).
      security:
        - bearerAuth: []
      parameters:
        - in: path
          name: rideId
          required: true
          schema:
            type: string
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UpdateRideStatusRequest'
      responses:
        '200':
          description: Corrida atualizada
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Ride'
        '401':
          description: Não autorizado
        '403':
          description: Usuário sem permissão (não é admin)
        '404':
          description: Corrida não encontrada

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

  schemas:
    RegisterRequest:
      type: object
      required: [name, email, password, role]
      properties:
        name:
          type: string
          example: João Silva
        email:
          type: string
          format: email
          example: joao@example.com
        password:
          type: string
          format: password
        role:
          type: string
          enum: [passenger, admin]
          example: passenger

    LoginRequest:
      type: object
      required: [email, password]
      properties:
        email:
          type: string
          format: email
          example: joao@example.com
        password:
          type: string
          format: password

    AuthResponse:
      type: object
      properties:
        accessToken:
          type: string
          example: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
        tokenType:
          type: string
          example: Bearer
        expiresIn:
          type: integer
          example: 3600
        user:
          $ref: '#/components/schemas/User'

    User:
      type: object
      properties:
        id:
          type: string
          example: usr_123
        name:
          type: string
        email:
          type: string
          format: email
        role:
          type: string
          enum: [passenger, admin]

    CreateRideRequest:
      type: object
      required: [originLat, originLng, destLat, destLng]
      properties:
        originLat:
          type: number
          format: double
          example: -23.55052
        originLng:
          type: number
          format: double
          example: -46.633308
        destLat:
          type: number
          format: double
          example: -23.559616
        destLng:
          type: number
          format: double
          example: -46.658767
        paymentMethod:
          type: string
          enum: [cash, card, pix]
          example: pix

    UpdateRideStatusRequest:
      type: object
      required: [status]
      properties:
        status:
          type: string
          enum: [requested, accepted, in_progress, completed, cancelled]
          example: in_progress

    Ride:
      type: object
      properties:
        id:
          type: string
          example: ride_123
        passenger:
          $ref: '#/components/schemas/User'
        driverId:
          type: string
          nullable: true
          example: drv_999
        status:
          type: string
          enum: [requested, accepted, in_progress, completed, cancelled]
        originLat:
          type: number
          format: double
        originLng:
          type: number
          format: double
        destLat:
          type: number
          format: double
        destLng:
          type: number
          format: double
        createdAt:
          type: string
          format: date-time
        updatedAt:
          type: string
          format: date-time
