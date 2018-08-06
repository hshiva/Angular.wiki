##controller

(function(){
"use strict"
angular.module("app")
.controller('myCntrl',['$scope','commonservice',
function($scope,commonservice){
$scope.getDetails= function(){

commonservice.getDetails($scope.id)
.then(function (response){
$scope.data = response.data;
});
};

$q.all([
$scope.Save($scope.student),
$scope.GetDetails($scope.id)
]).then(function(){
$scope.message="success"
},
function(){
$scope.message="failure"
}

}]

})


##service

(function(){
"use strict"
angular.module("myservice")
.service("commonservice",
[
'$http',function($http){

this.getDetails = function (id){
return $http({
method:'GET',type:'json', url:'Home/GetDetails',
params :{id:id,name:'shiva'}
});
};

this.Save= function(student){
return $http({
method:'POST',type:'json', url:'Home/Save',
headers:{'Content-Type':'application/x-www-form-urlencoded'
data:{student:JSON.stringify(student)}
});};

}
]

})