# R2D2BC
## Callback API
	<script>
        
        D2Reader.load({
            url: new URL("http....."),
            api: {
                updateCurrentlocation: function (location) {
                    return new Promise(function (resolve, reject) {
                        resolve(
                            location
                        )
                    })
                },
                addBookmark: function (bookmark) {
                    return new Promise(function (resolve, reject) {
                        bookmark.id = Math.random()
                        resolve(
                            bookmark
                        )
                    })
                },
                deleteBookmark: function (bookmark) {
                    return new Promise(function (resolve, reject) {
                        resolve(
                            bookmark
                        )
                    })
                }
            }
        }).then(instance => {
            console.log("D2Reader loaded ", instance);
        }).catch(error => {
            console.error("error.message ", error.message);
        });
  
	</script>
