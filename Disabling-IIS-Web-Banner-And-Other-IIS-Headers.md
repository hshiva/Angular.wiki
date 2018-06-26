<system.web>
  <httpRuntime enableVersionHeader="false" />
</system.web>

--------------------------

<system.webserver>
 <httpProtocol>
  <customerHeaders>
    <remove name ="X-Powered-By" />
    <remove name ="X-AspNet-Version" />
    <remove name ="X-AspNetMvc-Version" />
    <remove name ="server" />
    <remove name ="" />
    <clear />
  </customerHeaders>
 </httpProtocol>
</system.webserver>