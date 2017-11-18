### Sample State

`{   

    entities: {  
      users: {   
        1: {  
          id: 1,   
          username: "Wild_one",  
          age: 28,    
          email: "ww@appacademy.io",   
          phone: 1234567890,     
          hosting: false,      
          city: "San Francisco",     
          country: "United States"        
          aboutMe: "yadyyada"    
        },   
        15: { 
          id: 15,        
          username: "WhitePanda",     
          age: 48,    
          email: "gigglemonster@aim.com",   
          phone: 2436569843,    
          hosting: true,       
          city: "Baltimore",        
          country: "United States",      
          aboutMe: "I do a lot of fun things."    
        } 
      },  
      locations: { 
        2: { 
          city: "San Francisco",  
          country: "United States",  
        },  
        7: { 
          city: "Baltimore",  
          country: "United States",  
        } 
      },  
      bookings: { 
        1: {    
          traveler: "Wild_one",     
          host: "WhitePanda",      
          city: "Baltimore",     
          country: "United States",     
          arrival: "12/19/2017",    
          departure: "12/29/2017",   
        }  
      },
      favorites: {
        1: {
          id: 1,     
          username: "Wild_one",    
          city: "Bali",
          country: "Indonesia"    
        }
      }
      references: {
        1: {
          user: "Wild_one",     
          author: "pizzaLunatic",     
          recommendation: true,    
          rating: 4,     
          body: "She showed me a wonderful time exploring the city she loves.     
                 What a great cook!",    
        }
      }
    },
    ui: { 
      loading: true/false
    },
    errors: { 
      login: ["Invalid username or password."],
      booking: ["Please set your trip dates."],
    },
    session: { 
      id: 73,
      username: "DrAmaze",
    } 
}`