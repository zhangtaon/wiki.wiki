### 1.配合elementUI库开发时，如果要覆盖库的默认样式，如：
<style lang="scss" scoped >
.el-input__inner{
    border-radius: 50px;
  }
</style>,
记住scoped要去掉，否则样式不会无效

### 2.定制覆盖elementUI popover、tooltip样式 
popover

    1.第一步设置popper-class（）
    <el-popover trigger="hover" placement="top" popper-class="video">
        <p v-for="name in scope.row.processName" :key="name">{{ name }}</p>
        <div slot="reference" class>
            <span class="green oblong">{{scope.row.processName[0]}}...</span>
        </div>
    </el-popover>

    2.第二步基于设置的类名进行相关css编写（sass语法）
    .el-popover {
      &.video{
        background: rgba(154, 162, 177, 0.95);//必须
        color: rgb(255, 255, 255);//可选
        border: 1px solid rgba(154, 162, 177, 0.95);//可选
        &.el-popper[x-placement^=top] {//必须
          .popper__arrow {
            border-top-color: rgba(154, 162, 177, 0.95);
            &:after{
              border-top-color: rgba(154, 162, 177, 0.95);
            }
          }
        }
      }
    }

tooltip

    1.第一步同上，指定 popper-class（需要注意的是tooltip 解析后多出一个isdask，出于权重的考虑，可以指定两个类名）
    <el-tooltip placement="top" popper-class="video-detail tip">
        <div slot="content">
           <p v-for="name in scope.row.processName" :key="name">{{ name }}</p>
        </div>
        <span class="green oblong">{{scope.row.processName[0]}}...</span>
    </el-tooltip>

    2.tooltip第二步同上，基于类名设置相关样式
    .tip.el-tooltip__popper[x-placement^="top"] .popper__arrow {
        border-top-color: rgba(154, 162, 177, 0.95);
    }
    .tip.el-tooltip__popper[x-placement^="top"] .popper__arrow:after {
        border-top-color: rgba(154, 162, 177, 0.95);
    }
    .el-tooltip__popper.video-detail.tip {
        background: rgba(154, 162, 177, 0.95);
    }
### 3.定制覆盖elementUI table表格组件 隔行换色样式 
    //隔行交替颜色 start---
    .el-table th,
    .el-table tr {
        background-color: transparent;
    }
    //表格每行下边框
    .el-table td,
    .el-table th.is-leaf {
        border-bottom: 1px solid #7ac0ff;
    }
    //基数行颜色区分
    .el-table td,
    .el-table th {
     // background-color: rgba(72, 146, 250, 0.2);
        background: rgba(58, 69, 82, 0.5);
    }
    //所有行颜色
    .el-table--striped .el-table__body tr.el-table__row--striped td {
        background: transparent;
    }
    //隔行交替颜色 end---
### 3.定制覆盖elementUI table表格组件  鼠标滑过高亮控制
    .el-table--enable-row-hover .el-table__body tr:hover > td {
        background: rgba(135, 179, 241, 0.5);
    }
### 4.表格相关

    .el-table {
        font-size: 14px;
        color: #fff;
        &.video-space-box {
          td {
            border: none;
          }
        }
      }
      .el-table,
      .el-table__expanded-cell {
        background-color: transparent;
      }
