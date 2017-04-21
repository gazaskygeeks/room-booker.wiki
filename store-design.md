
`{
  userInfo:{
    id: integer,
    icon:string,
    email:string,
    firstName:string,
    lastName:string
    },
  weekBookings:[
                 {id:integer,
                  eventName:string,
                  bookedBy:string,
                  bookDate:Date,
                  bookedFrom:time,
                  bookedTo:time},
                ...
               ],
userReservations:[
                   {id:integer,
                    eventName:string,
                    bookDate:Date,
                    bookedFrom:time,
                    bookedTo:time},
		    ...
		]
}
`
