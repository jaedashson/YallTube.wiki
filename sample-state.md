```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "kids_react",
        url: "yalltube.com/users/1",
        channelViewCount: 2000000,
        subscriberCount: 6000,
        videoIds: [11, 20, 21]
      },
      2: {
        id: 2,
        username: "charles_domery",
        url: "yalltube.com/users/2",
        channelViewCount: 7000000000,
        subscriberCount: 6000000,
        videoIds: [8, 9, 10, 12]
      },
      1001: {
        id: 1001,
        username: "gen_chuikov",
        url: "yalltube.com/users/1001"
      },
      1002: {
        id: 1002,
        username: "xxx_red_army_xxx",
        url: "yalltube.com/users/1002"
      },
      1003: {
        id: 1003,
        username: "moist_nugget",
        url: "yalltube.com/users/1003"
      },
      2001: {
        id: 2001,
        username: "i_luv_durian",
        url: "yalltube.com/users/2001"
      },
      2002: {
        id: 2002,
        username: "i_h8_durian",
        url: "yalltube.com/users/2002"
      }
    }
    videos: {
      11: {
        id: 11,
        title: "Kids React to the Battle of Stalingrad",
        description: "Kids say the darnedest things about the bloodiest battle of the Second World War",
        uploaderId: 1,
	url: "yalltube.com/videos/1",
        viewCount: 1129619,
        likeCount: 1942,
        dislikeCount: 1943,
        commentIds: [101, 102, 103],
        date: 2020-01-01
      },
      12: {
        id: 12,
        title: "Durian mukbang",
        description: "20 durians in one sitting challenge",
        uploaderId: 2,
        url: "yalltube.com/videos/2",
        viewCount: 320000000,
        likeCount: 450,
        dislikeCount: 39,
        commentIds: [201, 202],
        date: 2020-02-01
      },
    },
    comments: {
      101: {
        id: 101,
        body: "We will defend this city or die in the attempt.",
        video_id: 11,
        author_id: 1001,
        upvoteCount: 100,
        downvoteCount: 1,
        date: 2020-01-01
      },
      102: {
        id: 102,
        body: "We are entering hell.",
        video_id: 11,
        author_id: 1002,
        upvoteCount: 0,
        downvoteCount: 0,
        date: 2020-01-02
      },
      103: {
        id: 103,
        body: "No, this isn't hell, this is ten times worse than hell.",
        video_id: 11,
        author_id: 1003,
        parent_comment_id: 102,
        upvoteCount: 1000,
        downvoteCount: 0,
        date: 2020-01-03
      },
      201: {
        id: 201,
        body: "Durian is delicious",
        video_id: 12,
        author_id: 2001,
        upvoteCount: 50,
        downvoteCount: 50,
        date: 2020-02-01
      },
      202: {
        id: 202,
        body: "Durian is gross",
        video_id: 12,
        author_id: 2002,
        parent_comment_id: 201,
        upvoteCount: 50,
        downvoteCount: 50,
        date: 2020-02-02
      }
    }
  },
  ui: {
    loading: false
  },
  errors: {
    videoUploadForm: ["Must upload a video file", "Title cannot be blank"],
    commentForm: ["Comment cannot be blank"]
  },
  session: {
    currentUserId: 1003
  }
}