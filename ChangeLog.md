## Changelogs

### Version: Beta

2019-04-23

Upgrade deps:
  - yf-fpm-server@2.6.1
  - fpm-plugin-rbac-mysql@1.1.0
  - fpm-plugin-user-server@1.1.0

Add deps:
  - fpm-dbm-cli 

Add a new npm script:
  - `dbm`
  
    Run `npm run dbm` to generate the `meta/*.json` to `sql/*.sql`

Upgrade the test unit: use async/await to run the test unit!

FixBugs:

 - Always cant run the mock/*.sql
    
    See the detail:  
[https://github.com/team4yf/fpm-cms-ng1-starter/commit/ed0b3bacfd210f0686c3cfd2d8e218547ec60824](https://github.com/team4yf/fpm-cms-ng1-starter/commit/ed0b3bacfd210f0686c3cfd2d8e218547ec60824)

***

2018-11-7

Change:
- gulp

  update gulp to version: 4.x.
  The gulpfile.js should be change
  ```javascript
  // Before
  gulp.task('default', [ 'jshint', 'copy-vender']);
  // After
  gulp.task('default', gulp.parallel( 'jshint', 'copy-vender', function(done){
    done();
  }));
  ```

- upload plugin config `upload.storage` = `disk`

- upgrade `backup.py`

2018-10-31

Add:
- Buckup.py
- 404page
- use `contentDom.val()` to get the val of the `Editor`

