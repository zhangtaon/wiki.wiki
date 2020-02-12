### 渐变背景

    background: -webkit-linear-gradient(
      bottom,
      #1c245d,
      #234080
    ); // Safari 5.1 - 6
    background: -o-linear-gradient(top, #1c245d, #234080); // Opera 11.1 - 12
    background: -moz-linear-gradient(top, #1c245d, #234080); //Firefox 3.6 - 15
    background: linear-gradient(to top, #1c245d, #234080);
  
### 改变宽度过度动画从右向左
   .el-input__inner{
     float：right；//从左向右（left）
     height: 24px;
     border-radius: 12px;
     transition: width .3s;
     width: 0;
  }