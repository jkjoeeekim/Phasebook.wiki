# Sample state, homepage (`posts#index`)
```
{
	entities: {
		posts: {
			1: {
				id: 1,
				body: "Picture of my vacation!",
				picture_id: 5,
				author_id: 20,
				comments: [4],
				likes: [30, 40, 60, 150]
			},
			2: {
				id: 2,
				body: "Anyone have recommendations for pasta restaurants?",
				author_id: 30,
				comments: [7, 10, 15],
				likes: [20, 40, 150]
			},
			4: {
				id: 4,
				body: "That looks amazing!",
				post_id: 1,
				author_id: 40,
				likes: [20, 30]
			},
			7: {
				id: 7,
				body: "Theres one downtown that's really good",
				post_id: 2,
				author_id: 40
			},
			10: {
				id: 10,
				body: "You should try this place called Il Paco",
                                post_id: 2,
				author_id: 60,
				likes: [150, 30]
			},
			15: {
				id: 15,
				body: "I was there last night, it was amazing! You need to try it",
                                post_id: 2,
				author_id: 150,
				likes: [30]
			}
		},
		comments: {
			4: {
				id: 4,
				body: "That looks amazing!",
				post_id: 1,
				author_id: 40,
				likes: [20, 30]
			},
			7: {
				id: 7,
				body: "Theres one downtown that's really good",
				post_id: 2,
				author_id: 40
			},
			10: {
				id: 10,
				body: "You should try this place called Il Paco",
                                post_id: 2,
				author_id: 60,
				likes: [150, 30]
			},
			15: {
				id: 15,
				body: "I was there last night, it was amazing! You need to try it",
                                post_id: 2,
				author_id: 150,
				likes: [30]
			}
		},
		users: {
			20: {
				id: 20,
				first_name: "John",
				last_name: "Lee",
				email: "JohnLee@example.com",
				birthday: 01 - 01 - 2000,
				gender: "male",
				high_school: "Woodrow Wilson High School",
				current_city: "Los Angeles",
				hometown: "San Francisco",
				relationship_status: "Married",
				relationship_id: 30,
				language: "English"
			},
			30: {
				id: 30,
				first_name: "Valerie",
				last_name: "Lee",
				email: "ValerieLee@example.com",
				birthday: 05 - 05 - 2000,
				gender: "female",
				workplace: "Los Angeles Times",
				college: "Cal State Los Angeles",
				high_school: "Chino Hills High School",
				current_city: "Los Angeles",
				hometown: "Los Angeles",
				relationship_status: "Married",
				relationship_id: 20,
				religious_views: "Catholic",
				language: "English",
				address: "1234 address st. Los Angeles, CA 12345",
				phone_number: "123-456-7890"
			},
			40: {
				id: 40,
				first_name: "David",
				last_name: "Dune",
				email: "DavidDune@example.com",
				birthday: 01 - 01 - 1990,
				gender: "male"
			},
			60: {
				id: 60,
				first_name: "Andy",
				last_name: "Li",
				email: "AndyLi@example.com",
				birthday: 01 - 01 - 2005,
				gender: "male"
			},
			150: {
				id: 150,
				first_name: "Jennifer",
				last_name: "Win",
				email: "JenniferWin@example.com",
				birthday: 05 - 05 - 1990,
				gender: "female"
			}
		},
		pictures: {
			5: {
				id: 5,
				image_url: "https://www.image.com/image",
				post_id: 1,
				user_id: 20
			}
		}
	},
	ui: {
		loading: true / false,
		modal: true / false
	},
	errors: {
		login: ["Incorrect username/password combination"],
		postForm: ["Post body can't be blank"]
	},
	session: {
		currentUserId: 20,
		currentUserFriends: [30, 40, 60, 150]
	}
}
```

# Sample state, user's page (`users#show`)
```
{
	entities: {
		posts: {
			3: {
				id: 3,
				body: "Picture with my husband during our vacation!",
                                user_id: 30,
				picture_id: 7,
				author_id: 30,
				comments: [5],
				likes: [20, 40, 60, 150]
			},
			5: {
				id: 5,
				body: "It was amazing!",
				post_id: 3,
				author_id: 20,
				likes: [30]
			},
			6: {
				id: 6,
				body: "Happy Birthday!!",
                                user_id: 30,
				author_id: 20,
				comments: [8, 9, 11],
				likes: [30, 40, 60, 150]
			},
			8: {
				id: 8,
				body: "Omg, it's your birthday? Happy Birthday~",
				post_id: 6,
				author_id: 40,
				likes: [30]
			},
			9: {
				id: 9,
				body: "Happy Birthday Valerie!",
				post_id: 6,
				author_id: 60,
				likes: [150, 30]
			},
			11: {
				id: 11,
				body: "Thanks everyone~!",
				post_id: 6,
				author_id: 30,
				likes: [20, 40, 60, 150]
			}
		},
		users: {
			20: {
				id: 20,
				first_name: "John",
				last_name: "Lee",
				email: "JohnLee@example.com",
				birthday: 01 - 01 - 2000,
				gender: "male",
				high_school: "Woodrow Wilson High School",
				current_city: "Los Angeles",
				hometown: "San Francisco",
				relationship_status: "Married",
				relationship_id: 30,
				language: "English"
			},
			30: {
				id: 30,
				first_name: "Valerie",
				last_name: "Lee",
				email: "ValerieLee@example.com",
				birthday: 05 - 05 - 2000,
				gender: "female",
				workplace: "Los Angeles Times",
				college: "Cal State Los Angeles",
				high_school: "Chino Hills High School",
				current_city: "Los Angeles",
				hometown: "Los Angeles",
				relationship_status: "Married",
				relationship_id: 20,
				religious_views: "Catholic",
				language: "English",
				address: "1234 address st. Los Angeles, CA 12345",
				phone_number: "123-456-7890",
			},
			40: {
				id: 40,
				first_name: "David",
				last_name: "Dune",
				email: "DavidDune@example.com",
				birthday: 01 - 01 - 1990,
				gender: "male"
			},
			60: {
				id: 60,
				first_name: "Andy",
				last_name: "Li",
				email: "AndyLi@example.com",
				birthday: 01 - 01 - 2005,
				gender: "male"
			},
			150: {
				id: 150,
				first_name: "Jennifer",
				last_name: "Win",
				email: "JenniferWin@example.com",
				birthday: 05 - 05 - 1990,
				gender: "female"
			}
		},
		pictures: {
			7: {
				id: 7,
				image_url: "https://www.image.com/image2",
				post_id: 3,
				user_id: 30
			}
		},
	},
	ui: {
		loading: true / false,
		modal: true / false
	},
	errors: {
		login: ["Incorrect username/password combination"],
		postForm: ["Post body can't be blank"]
	},
	session: {
		currentUserId: 30,
		currentUserFriends: [20, 40, 60, 150]
	}
}
```