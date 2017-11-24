### Sample State

`{   

    entities: {     
      users: {   
        1: {  
          id: 1,   
          username: "Wild_one",  
          age: 28,    
          email: "ww@appacademy.io",   
          phone: "1234567890",     
          hosting: false,      
          location_id: 2,        
          aboutMe: "yadyyada"    
        },   
        15: { 
          id: 15,        
          username: "WhitePanda",     
          age: 48,    
          email: "gigglemonster@aim.com",   
          phone: "2436569843",    
          hosting: true,       
          location_id: 7,      
          aboutMe: "I do a lot of fun things."    
        } 
      },  
      locations: { 
        2: { 
          street: "Godeus st",  
          neighborhood: "Bernal Heights",  
          img_url: "http://www.gertchristen.org/wordpress/wp-content/uploads/2016/03/san-francisco-san-francisco-
                    bay-1112x630.jpg",       
        },  
        7: { 
          street: "Geary Ave",  
          neighborhood: "Inner Richmond",  
          img_url: "http://www.trbimg.com/img-58d349a8/turbine/bs-bz-baltimore-population-loss-jumps-20170322",    
        } 
      },  
      bookings: { 
        1: {    
          traveler: "Wild_one",     
          host: "WhitePanda",      
          location_id: 7,   
          arrival: "12/19/2017",    
          departure: "12/29/2017",   
        }  
      },
      favorites: {
        1: {
          id: 1,     
          username: "Wild_one",    
          location_id: 13    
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