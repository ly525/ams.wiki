```js

/**
 * http://localhost:8081/ams/example/#/cases-block/list/report
 *
 * 步骤：
 * 1. 新增.js 文件之后，需要记得在 examples/router/src/ams-config/index.js 中 import 一下
 *
 *
 * 涉及功能点：
 * 1. 自定义 list request 请求
 * 2. response handler 定义
 * 3.
 *
 * 1. yapi mock success 返回 true
 * 2. yapi mock 怎么返回>0 的值？
 *
 * Bug：
 * 1. field通用配置 较为难找 https://vipshop.github.io/ams/api/resource.html#field%E9%80%9A%E7%94%A8%E9%85%8D%E7%BD%AE
 * 2. 文档 404
 *
 *
 * TODO
 * 1. table field 的格式化操作
 * 2. 集成 vue 的 global filter（全局过滤器）
 *
 * 3. props 透传至 el-table(v-bind="block.props") 没有写在文档中，还是在代码中找到的（src/blocks/table/table.vue），
 * 后来发现是有的，但貌似是这个在每个block中也写一个也不错？
 * https://vipshop.github.io/ams/api/block.html#%E9%80%9A%E7%94%A8%E9%85%8D%E7%BD%AE
 *
 *
 *
 *
 */
import ams from '@ams-team/ams';
import columns from './student-report/columns';
import searchForm from './student-report/form';
/**
 *
 * examples/router/src/ams-config/router.js
 * {
        name: 'IM-监控报表',
        path: 'student-report', // 即 http://localhost:8081/ams/example/#/cases-block/list/student-report
        block: 'student-report' // 即 ams.block('student-report')
   },
 *
 */
ams.block('student-report', {
    ctx: 'view',
    type: 'table',
    resource: {
        // key: 'id',
        foreignKeys: ['date', 'userId', 'text', 'password'],
        api: {
            prefix: '',
            withCredentials: true,
            create: 'create',
            update: 'update',
            read: 'read',
            delete: 'delete',
            // TODO 需要结合参数来做
            list: {
                path: '/mock-api/report/list',
                getter: {
                    successCode: true,
                    codeKey: 'success',
                    dataPath: 'data.list',
                    totalPath: 'data.total' // 接口有 total 字段，则会触发后端分页
                },
                requestAdaptor(data) {
                    // data.searchs
                    // data.otherSlot1
                    // data.otherSlot2
                    return data;
                },
            }
            // TODO list 拿到的结果是 是赋值给谁呢了？
            // list: {
            //     path: '/crm-access/onlineCustomerService/report/imMonitor',
            //     method: 'post',
            //     params: { 'pageNum': 1, 'pageSize': 10, 'startDate': 1596211200000, 'endDate': 1596902399999 },
            //     data: { 'pageNum': 1, 'pageSize': 10, 'startDate': 1596211200000, 'endDate': 1596902399999 },
            //     arg: { 'pageNum': 1, 'pageSize': 10, 'startDate': 1596211200000, 'endDate': 1596902399999 },
            //     // successCode: 0,
            //     transform(data) {
            //         return data.map(item => {
            //             item.testTextarea = '测试字段';
            //             return item;
            //         });
            //     }
            // }
        },
        // TODO 批量指定 width
        fields: columns,
    },
    // 排序设置（列表特有）
    'sorts': {
        'id': true,
    },
    props: {
        height: 'calc(100vh - 250px)'
        // 自动加上索引
        // type: 'index',
        // 定义列表操作项的宽度
        // 'operations-width': 300,
    },
    options: {
        // 支持拖拽
        // drag: true
    },
    'operations': {
        // 'search': {
        //     'slot': 'searchs',
        //     'type': 'button',
        //     'props': {
        //         size: 'mini',
        //         'type': 'primary'
        //     },
        //     tooltip: '123',
        //     'label': '搜索',
        //     'event': 'list'
        // },
        delete: {
            type: 'button',
            props: {
                size: 'mini',
                type: 'primary'
            },
            label: '删除1'
        }
    },
    on: {
        // 'cell-click': function() {
        //     console.log('cell-click', this);
        //     this.$refs.amsTable.clearFilter();
        // },
        'list-success': function (res) {
            console.log(res);
        }
    },
    data: {
        pageSize: 20,
        // 定义分页数
        pageSizes: [10, 20],
        layout: 'total, prev, pager, next',
        userOptions: []
    },
    events: {
        submit: '@submit',
        // 如果需要异步呢？比如查询下拉菜单和加载表格数据 没有依赖关系？
        init: '@querySkillGroupOptions @list @afterRequest',
        // init: '@list:1234,222',
        // init: '@list @afterRequest',
        edit: '@routerPush:/list/edit',
        replace: '@routerReplace:/list/edit',
        back: '@routerGo:-1'
    },

    actions: {
        async querySkillGroupOptions() {
            // const res = await ams.request({
            //     method: 'get',
            //     url: '/crm-access/onlineCustomerService/report/categoryListForQuery',
            //     // data: '',
            //     // params: '',
            //     // headers: '',
            //     withCredentials: true,
            //     // contentType: ''
            // });
            // // TODO 数据加载后，如何更新某个组件的 props
            // if (res.data.success) {
            //     // ams.$blocks.searchForm.block.operations.submit.props.size = 'large';
            //     // ams.$blocks.searchForm.fields.selectKey.props.options = res.data.data;
            //     // ams.$blocks.searchForm.resource.fields.userId.props.options = res.data.data;
            //     // this.block.operations.userId.field.props.options = res.data.data;
            // }
        },
        afterRequest({ $prevReturn }) {
            console.log('beforeRequest', $prevReturn);
        },
        deleteAct() {
            this.callAction('@delete').then(res => {
                console.log('delete', res);
            });
        },
        submit({ $prevReturn }) {
            console.log('list-submit', $prevReturn);
        },
        async addItem() {
            const res = await this.callAction('@create');
            console.log('addItem action', res);
        },
        customEdit(params) {
            // console.log('customEdit', params)
            this.callAction('routerPush', {
                name: '编辑',
                query: { id: params.$prevReturn.id }
            });
        },
        resetItem() {
            this.data.rightTop.id = '';
            this.data.leftBottom.id2 = '';
            this.data.searchs.radioButton = '';
        },
        delete() {
            console.log(...arguments);
        }
    },
    blocks: {
        searchForm: searchForm,
        // listTableTop: {
        //     slot: 'tableTop',
        //     type: 'component',
        //     options: {
        //         is: 'div',
        //         text: '我是列表区块表格顶部的插槽内容！！'
        //     },
        //     style: {
        //         padding: '20px',
        //         border: '1px solid #f60'
        //     }
        // }
    }
});

```