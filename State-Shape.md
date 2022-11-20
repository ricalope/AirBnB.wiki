```javascript
store = {
  session: {
    user: {
      userInfo
    }
  },
  spots: {
    allSpots: {
      [spotId]: {
        spotInfo
      }
    },
    oneSpot: {
      spotInfo,
      SpotImages: {
        SpotImagesInfo
      },
      Owner: {
        OwnerInfo
      }
    }
  },
  reviews: {
    spot: {
      [reviewId]: {
        reviewInfo
      }
    }
  }
}
```
