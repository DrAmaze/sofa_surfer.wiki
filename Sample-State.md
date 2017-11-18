### Sample State

`{   

    entities: {  
      users: {   
        1: {  
          id: 1,   
          username: "Wild_one",  
          hosting: false,      
          city: "San Francisco",     
          country: "United States"        
        },   
        15: { 
          id: 15,        
          username: "WhitePanda",    
          hosting: true,       
          city: "Baltimore",        
          country: "United States"      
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