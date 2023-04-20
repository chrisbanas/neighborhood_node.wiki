```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'johndoe',
        email: 'johndoe@example.com',
        birthDate: '2000-05-01',
        zipCode: '12345',
        bio: 'I am a software engineer who loves hiking and playing guitar.',
        neighborhoodId: 1,
        profileImageUrl: 'https://example.com/profile-images/john.jpg'
      },
      2: {
        id: 2,
        username: 'janedoe',
        email: 'janedoe@example.com',
        birthDate: '1985-12-26',
        zipCode: '67890',
        bio: 'I am a teacher who enjoys reading and traveling.',
        neighborhoodId: 2,
        profileImageUrl: 'https://example.com/profile-images/jane.jpg'
      }
    },
    posts: {
      1: {
        id: 1,
        body: 'I just went on a great hike in the neighborhood park!',
        authorId: 1,
        neighborhoodId: 1,
        location: GPS coordinates,
        postImageUrl: 'https://example.com/post-images/hike.jpg'
      },
      2: {
        id: 2,
        body: 'Does anyone know a good local restaurant for breakfast?',
        authorId: 2,
        neighborhoodId: 2,
        location: GPS coordinates,
        postImageUrl: null
      }
    },
    likes: {
      1: {
        id: 1,
        userId: 1,
        postId: 1,
      },
      2: {
        id: 2,
        userId: 2,
        postId: 1,
      }
    },
    comments: {
      1: {
        id: 1,
        userId: 3,
        postId: 2,
        content: 'This is a comment',
        location: GPS coordinates,
        commentImageUrl: 'https://example.com/comment-images/comment.jpg'
      },
      2: {
        id: 2,
        userId: 4,
        postId: 2,
        content: 'Another comment',
        location: GPS coordinates,
        commentImageUrl: 'https://example.com/comment-images/comment.jpg'
      }
    },
    neighborhoods: {
      1: {
        id: 1,
        name: 'Downtown',
        zipCode: '12345'
      },
      2: {
        id: 2,
        name: 'Uptown',
        zipCode: '67890'
      }
    },
    groups: {
      1: {
        id: 1,
        creatorId: 123,
        neighborhoodId: 1,
        location: '123 Main St',
        private: true,
        public: false,
        title: 'Book Club',
        description: 'A group for book lovers',
        groupImageUrl: 'https://example.com/group-images/book_club.jpg'
      },
      2: {
        id: 2,
        creatorId: 456,
        neighborhoodId: 2,
        location: '456 Elm St',
        private: false,
        public: true,
        title: 'Dog Owners Group',
        description: 'A group for dog owners in the area',
        groupImageUrl: 'https://example.com/group-images/dog_owners_group.jpg'
      }
    },
    events: {
      1: {
        id: 1,
        creatorId: 2,
        neighborhoodId: 1,
        title: 'Community Cleanup',
        description: 'Join us for a community cleanup event!',
        location: 'Central Park',
        startTime: '2023-05-01T10:00:00Z',
        endTime: '2023-05-01T12:00:00Z',
        eventImageUrl: 'https://example.com/event-images/community_cleanup.jpg'
      },
      2: {
        id: 2,
        creatorId: 1,
        neighborhoodId: 2,
        title: 'Movie Night',
        description: 'Join us for a movie night in the park!',
        location: 'Uptown Park',
        startTime: '2023-05-05T20:00:00Z',
        endTime: '2023-05-05T23:00:00Z',
        eventImageUrl: 'https://example.com/event-images/movie_night.jpg'
      }
    }
    classifieds: {
      1: {
        id: 1,
        authorId: 2,
        neighborhoodId: 1,
        title: 'Sofa for sale',
        description: 'Comfortable and in good condition.',
        location: '123 Main St',
        price: 300,
        free: false,
        category: 'Furniture',
        classifiedsImageUrl: 'https://example.com/classifieds-images/sofa.jpg'
      },
      2: {
        id: 2,
        authorId: 3,
        neighborhoodId: 2,
        title: 'Bike for free',
        description: 'In need of some repairs.',
        location: '456 Elm St',
        price: 0,
        free: true,
        category: 'Transportation',
        classifiedsImageUrl: 'https://example.com/classifieds-images/bike.jpg'
      }
    },
    privateChats: {
      1: {
        id: 1,
        senderId: 1,
        recipientId: 2,
        message: 'Hey, how are you?',
        sentAt: '2023-04-15T15:00:00Z',
        readAt: '2023-04-15T16:00:00Z'
      },
      2: {
        id: 2,
        senderId: 3,
        recipientId: 1,
        message: 'Can you help me with this project?',
        sentAt: '2023-04-15T17:00:00Z',
        readAt: null
      }
    }
    polls: {
      1: {
        id: 1,
        creatorId: 1,
        title: "Best Pizza in Town",
        description: "Vote for your favorite pizza place in town",
        options: [
          {
            id: 1,
            label: "Joe's Pizza",
            votes: [1, 2, 3]
          },
          {
            id: 2,
            label: "Tony's Pizza",
            votes: [4, 5]
          },
          {
            id: 3,
            label: "Mario's Pizza",
            votes: []
          }
        ],
        startAt: '2023-04-15T12:00:00Z',
        endAt: '2023-04-16T12:00:00Z'
      },
      2: {
        id: 2,
        creatorId: 2,
        title: "Favorite Color",
        description: "Vote for your favorite color",
        options: [
          {
            id: 1,
            label: "Red",
            votes: [1, 2, 3]
          },
          {
            id: 2,
            label: "Blue",
            votes: [4, 5]
          },
          {
            id: 3,
            label: "Green",
            votes: [6]
          }
        ],
        startAt: '2023-04-14T12:00:00Z',
        endAt: '2023-04-16T12:00:00Z'
      }
    },
    ui: {
      currentUserId: 1,
      loading : true / false,
      modal: true/false,
      isFetching: false,
      error: null
    },
    errors: {
      login: ["Incorrect username/password combination"],
      postForm: ["Post cannot be blank"]
    },
    session: {
      session: { currentUserId: 1 }
    }
  }
}
```