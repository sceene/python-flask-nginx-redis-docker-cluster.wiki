#### Load Balance Test
We use the "least_conn" method for load balancing in this example.<br>
http://nginx.org/en/docs/http/ngx_http_upstream_module.html?&_ga=1.1102705.1159608743.1458430457#least_conn

So.. let's watch it work.<br>
Make sure you have ssh client open and have used "docker-compose up" to start container. <br>
Have browser window open to: http://162.243.141.82/ (or whatever your ip is)

Refresh the browser a couple times and you should see the nodes rotate in ssh client. <br>
node1_1 >> node2_1  >> node3_1 

To see that really work well, use http://loader.io (free) to put some pressure on.

#### Crash Test<br>
Refresh browser frequently in each step to watch load balancing. As you take down each node, you should see a 3 second (or whatever it's set at) delay as the dead node is accessed. This delay is set in the nginx.conf file. 

    docker-compose stop  # make sure everything is stopped
    docker-compose start  # start everything
    docker stop app_node1_1  # ohh no.. node down
    docker stop app_node2_1  # ohh no.. another node down
