### Sample State

`{   

    entities: {  
      users: {   
        1: {  
          id: 1,   
          username: "Wild_one"  
        },   
        15: { 
          id: 15,    
          username: "WhitePanda" 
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
          city: "Baltimore",
          country: "United States",
          arrival: "12/19/2017",
      },  
    },
    ui: { 
      loading: true/false 
    },
    errors: { 
      login: ["Invalid username or password"],
    },
    session: { 
      id: 73,
      username: "DrAmaze",
    } 
}`