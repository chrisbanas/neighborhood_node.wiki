```{
  entities: {
    users: {
      1: {
        id: 1,
        name: 'John',
        location: 'San Francisco, CA',
        profileImageUrl: 'https://example.com/profile-images/john.jpg'
      },
      2: {
        id: 2,
        name: 'Jane',
        location: 'Los Angeles, CA',
        profileImageUrl: 'https://example.com/profile-images/jane.jpg'
      }
    },
    posts: {
      1: {
        id: 1,
        title: 'Lost Dog',
        body: 'Lost dog near Golden Gate Park. Please help us find our beloved pet.',
        authorId: 1,
        location: 'San Francisco, CA',
        timestamp: '2023-04-15T13:30:00',
        comments: [1, 2],
        likes: [1, 2]
      },
      2: {
        id: 2,
        title: 'Garage Sale',
        body: 'Garage sale this weekend. Come check out our items!',
        authorId: 2,
        location: 'Los Angeles, CA',
        timestamp: '2023-04-16T10:00:00',
        comments: [3],
        likes: [3, 4]
      }
    },
    likes: {
      1: {
        id: 1,
        postId: 1,
        userId: 1
      },
      2: {
        id: 2,
        postId: 1,
        userId: 2
      },
      3: {
        id: 3,
        postId: 2,
        userId: 1
      },
      4: {
        id: 4,
        postId: 2,
        userId: 2
      }
    },
    comments: {
      1: {
        id: 1,
        postId: 1,
        userId: 2,
        text: 'I saw a similar dog in my neighborhood yesterday. I will keep an eye out.',
        timestamp: '2023-04-15T14:00:00'
      },
      2: {
        id: 2,
        postId: 1,
        userId: 1,
        text: 'Thank you so much!',
        timestamp: '2023-04-15T14:30:00'
      },
      3: {
        id: 3,
        postId: 2,
        userId: 1,
        text: 'What kind of items will you be selling?',
        timestamp: '2023-04-16T10:30:00'
      }
    },
    neighborhoods: {
      1: {
        id: 1,
        name: 'Mission District',
        city: 'San Francisco',
        state: 'CA'
      },
      2: {
        id: 2,
        name: 'Westwood',
        city: 'Los Angeles',
        state: 'CA'
      }
    },
    groups: {
      1: {
        id: 1,
        name: 'Mission District Foodies',
        neighborhoodId: 1,
        description: 'A group for food lovers in the Mission District'
      },
      2: {
        id: 2,
        name: 'Westwood Book Club',
        neighborhoodId: 2,
        description: 'A book club for
```