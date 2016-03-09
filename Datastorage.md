# Community
* id: number
* label: string
* communityManagerId: number

# Article
* id: number
* communityId: number
* authorId: number
* title: string
* content: string
* picture: ?
* date: date

# User
* id: number
* rights: string
* email: string
* password: string
* firstName: string
* lastName: string
* profession: string
* workPlace: string
* communites: string[]
* picture: ?

# Comment
* id: number
* articleId: number
* authorId: number 
* text: string