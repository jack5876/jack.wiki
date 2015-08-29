Welcome to the jack wiki!

var myApp = angular.module("enterpriseApp",["ui.router","globalDirectives"]);

myApp.controller('stickyCtrl',['$scope','tabledataSource','dataService','$timeout',
    function($scope,tabledataSource,dataService,$timeout){

        $scope.firstTabActiveClass = true;
        $scope.secondTabActiveClass = false;

        //fornavigation
        $scope.sticky_notification = true;

       // $scope.myinpModel={};

        $scope.myData=[
            {
                "id": 100,
                "system_Date": "01-01-01",
                "status": "open",
                "severity": "severe",
                "caption": "logs/apps/fmap1/ 16:65:12 ios connect fail localhost:89999 connection refused connect ",
                "severity_img":"images/severe.png",
                "source": "logs/apps/fmap"
            },
            {
                "id": 112,
                "system_Date": "01-2-15",
                "status": "open",
                "severity": "warning",
                "caption": "logs/apps/fmap1/ 16:65:12 ios connect fail localhost:89999 connection refused connect",
                "severity_img":"images/warning.jpg",
                "source": "logs/apps/fmap"
            },
            {
                "id": 121,
                "system_Date": "01-01-15",
                "status": "open",
                "severity": "severe",
                "caption": "logs/apps/fmap1/ 16:65:12 ios connect fail localhost:89999 connection refused connect",
                "severity_img":"images/severe.png",
                "source": "logs/apps/fmap"
            },
            {
                "id": 145,
                "system_Date": "08-06-15",
                "status": "open",
                "severity": "severe",
                "caption": "logs/apps/fmap1/ 16:65:12 ios connect fail localhost:89999 connection refused connect",
                "severity_img":"images/severe.png",
                "source": "logs/apps/fmap"
            },
            {
                "id": 541,
                "system_Date": "08-06-01",
                "status": "open",
                "severity": "warning",
                "caption": "logs/apps/fmap1/ 16:65:12 ios connect fail localhost:89999 connection refused connect",
                "severity_img":"images/warning.jpg",
                "source": "logs/apps/fmap"
            },
            {
                "id":011,
                "system_Date": "06-09-01",
                "status": "open",
                "severity": "severe",
                "caption": "logs/apps/fmap1/ 16:65:12 ios connect fail localhost:89999 connection refused connect",
                "severity_img":"images/severe.png",
                "source": "logs/apps/fmap"
            },
            {
                "id": 101,
                "system_Date": "10-02-01",
                "status": "open",
                "severity": "warning",
                "caption": "logs/apps/fmap1/ 16:65:12 ios connect fail localhost:89999 connection refused connect",
                "severity_img":"images/warning.jpg",
                "source": "logs/apps/fmap"
            },
            {
                "id": 198,
                "system_Date": "09-05-01",
                "status": "open",
                "severity": "severe",
                "caption": "logs/apps/fmap1/ 16:65:12 ios connect fail localhost:89999 connection refused connect",
                "severity_img":"images/severe.png",
                "source": "logs/apps/fmap"
            },
            {
                "id": 211,
                "system_Date": "01-02-15",
                "status": "open",
                "severity": "warning",
                "caption": "logs/apps/fmap1/ 16:65:12 ios connect fail localhost:89999 connection refused connect",
                "severity_img":"images/warning.jpg",
                "source": "logs/apps/fmap"
            }


        ];

        $scope.mymobile_view = false;
        $scope.responsive_nav = false;

        $scope.mobile_nav = function(){
            $scope.mymobile_view = !$scope.mymobile_view;
            $scope.responsive_nav = !$scope.responsive_nav;
        };

        /*wireframe templatejs*/

        var SOURCE_FILE = 'table_response.xml';

        xmlTransform = function(data) {
            // console.log("transform data");
            var x2js = new X2JS();
            var json = x2js.xml_str2json( data );
            // console.log('json----xml transform file',json.Envelope.Body);
            return json.Envelope.Body;
        };
  


        $scope.sticky_tabData = dataService.getdata();

        if($scope.sticky_tabData != undefined){
            $scope.myData = $scope.sticky_tabData;
        }

        //  console.log('$scope.status',$scope.status)
        setData = function(data) {

            data.severity_img = data.severity_img.img._src;

            var current_Date = new Date();

            data.system_Date =current_Date.toLocaleString();

            //console.log('data.system_Date---------',data.system_Date);

            $scope.dataSet = data;


            $scope.myData.unshift($scope.dataSet);

            dataService.setdata($scope.myData);


        };

        //navigetion
        var timer;
        $scope.command_click = function(){
            timer = $timeout(function(){
                //  console.log('timeout-----');
                $scope.sticky_notification = false;
                tabledataSource.get(SOURCE_FILE,setData,xmlTransform);
            },6000)


        };

        $scope.wire_frameClick = function(){
            $timeout.cancel(timer);
            $scope.sticky_notification = true;

        };

        //ends navigetion



        //main page
        $scope.curent_click = function(){
            $scope.firstTabActiveClass = true;
            $scope.secondTabActiveClass = false;
        };

        $scope.search_click = function(){
            $scope.firstTabActiveClass = false;
            $scope.secondTabActiveClass = true;
        }



    }]);





/*Ui Route*/

myApp.config(["$stateProvider","$urlRouterProvider",function($stateProvider,$urlRouterProvider){

    $urlRouterProvider.otherwise('/wireframe/current');

    $stateProvider.state('wireframe',{
       url:'/wireframe',
       templateUrl:"wireframe.html"
    })
        .state('commandline',{
            url:'/commandline',
            templateUrl:"templates/fis.ui.rwd.commandline.html"
        })
        .state('wireframe.current',{
            url:'/current',
            templateUrl:"templates/currenttable_responsive.html"
        })
        .state('wireframe.search',{
            url:'/search',
            templateUrl:"templates/search-table_responsive.html"
        })

}]);



    /*service*/

myApp.service("dataService",function(){
    var data;
    this.setdata=function(info){
        data=info;

        // console.log('dataService',data);

    };
    this.getdata=function(){
        return data;

    }

});



/*factory for xml data*/
myApp.factory("tabledataSource",['$http',function($http){

    return{

        get : function(file,callback,transform){

            $http.get(
                'table_response.xml',
                {transformResponse:transform}
            ).
                success(function(data, status) {

                    callback(data);
                }).
                error(function(data, status) {
                    console.log("Request failed " + status);
                    alert('error')
                });
        }

    }

}]);

---------------------------------------------------------
Search html
<div ng-controller="searchtable_ctrl" class="col-md-12 col-sm-12">

    <div id="menu1">
        <h3>Search</h3>
        <select ng-model="myselectItem" ng-options="item for item in items" ng-change="search_selectChange()"></select>
        <br>
        <br>
        <p ng-show="selectbox_belowData"> <span>{{myselectItem}} :</span>  <input type="text" ng-model="sb_id">
             <button class="btn btn-primary fis-rwd-btn-primary " data-ng-click="customFilter(sb_id)">search</button></p>


        <br><br>

        <div class="table-responsive">
            <table st-table=displayDataCollection st-safe-src="tableDataArr"
                   class="table">
                <thead>
                <tr class="header">
                    <th width="4%">ID</th>
                    <th width="10%">system date</th>
                    <th width="8%">status</th>
                    <th width="6%">severity</th>
                    <th width="10%">source</th>
                    <th width="62%">caption</th>
                </tr>
                </thead>
                <tbody>
                <tr class="simple-table-row" st-select-row="row" data-ng-repeat="data in search_data track by $index"
                    ng-class="{bg_red:(data.severity == 'severe'), bg_yellow:(data.severity == 'warning')}">
                    <td width="4%">{{data.id}}</td>
                    <td width="10%">{{data.system_Date}}</td>
                    <td width="8%">{{data.status}}</td>
                    <td width="6%"><img ng-src="{{data.severity_img}}" style="width: 18px;"  title="{{data.severity}}"></td>
                    <td width="10%">{{data.source}}</td>
                    <td width="62%">{{data.caption}}</td>
                </tr>
                </tbody>

            </table>


        </div>


    </div>

</div>
------------------------------------------------------
index HTML
