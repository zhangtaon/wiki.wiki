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
