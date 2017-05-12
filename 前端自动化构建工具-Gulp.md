var gulp = require('gulp');
var concat = require('gulp-concat');
var uglify = require('gulp-uglify');
var rename = require('gulp-rename');
var jshint = require('gulp-jshint');
var rev = require('gulp-rev');


//默认命令，在cmd中输入gulp后，执行的就是这个任务(压缩js需要在检查js之后操作)
gulp.task('default', ['jshint', 'minifyjs', 'cssMini', 'image', 'font', 'html']);//, function () {
//gulp.start('minifyjs');
//});

//js语法检查
gulp.task('jshint', function () {
    return gulp.src('assets/js/*.js')
        .pipe(jshint())
        .pipe(jshint.reporter('default'));
});

//压缩，合并 js
gulp.task('minifyjs', function () {
    return gulp.src('assets/js/*.js')      //需要操作的文件
        .pipe(concat('main.js'))    //合并所有js到main.js
        .pipe(gulp.dest('productName/js'))       //输出到文件夹
        .pipe(rename({ suffix: '.min' }))   //rename压缩后的文件名
        .pipe(uglify())    //压缩
        .pipe(gulp.dest('productName/js'));  //输出
});


//css 压缩
var cleanCSS = require('gulp-clean-css');

gulp.task('cssMini', function () {
    return gulp.src('assets/css/*.css')
        .pipe(cleanCSS({
            advanced: false,
            compatibility: 'ie7',
            keepBreaks: false,
            keepSpecialComments: '*'
        }))
        .pipe(gulp.dest('productName/css/'))
});

//图片压缩
var imagemin = require('gulp-image');

gulp.task('image', function () {
    return gulp.src('assets/images/*.+(jpg|png|gif|svg)')
        .pipe(imagemin())
        .pipe(gulp.dest('productName/images'));
});

// //html压缩
var htmlmin = require('gulp-htmlmin');

gulp.task('html', function () {
    return gulp.src('assets/*.html')
        .pipe(htmlmin({ collapseWhitespace: true }))
        .pipe(gulp.dest('productName/'));
    //.pipe(livereload());
});

// .pipe(rev({//打版本号
//     'replaceReved': true,
//     'dirReplacements': {
//         'css': 'css'
//     }
// }))

//fontmin字体压缩
var fontmin = require('gulp-fontmin');

gulp.task('font', function () {
    return gulp.src('assets/font/*.+(eot|svg|ttf|woff)')
        .pipe(fontmin({
            text: '天地玄黄 宇宙洪荒',
        }))
        .pipe(gulp.dest('productName/font'));
});

// 编译Sass
var sass = require('gulp-sass');

gulp.task('sass', function () {
    return gulp.src('assets/sass/*.scss')
        .pipe(sass())
        .pipe(concat('mainsass.css'))
        .pipe(gulp.dest('assets/css'));
});

// 编译less
var less = require('gulp-less');

gulp.task('less', function () {
    return gulp.src('assets/less/*.less')
        .pipe(less())
        .pipe(concat('mainless.css'))
        .pipe(gulp.dest('assets/css'));
});