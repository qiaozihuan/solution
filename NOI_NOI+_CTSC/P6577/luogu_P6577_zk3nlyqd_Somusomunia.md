# KM 算法
## Step 1
最大权匹配嘛，所以我们就可以想到让每个点都选择与自己相连的边中权值最大的那一条边。
同时，由于边权的问题不是特别好处理，所以我们可以想到，把边权的问题转化成点权的问题。

**所以，问题就来了，怎么处理呢？**

在 KM 算法中有一个加做顶标的东西用来处理点权与边权的问题，其中，一条选择了的边的边权，用该边的左右两个节点的点权之和来表示。

由于我们一开始贪心地选择了每个节点中边权最大的那一条边，同时，为了方便处理，我们只对左边的点赋为与该点相连的边中权值最大的那一条边的权值，而对右边的点全部赋为 $0$。
```cpp
for(int i=1;i<=n;i++) for(int j=1;j<=n;j++) lx[i]=max(lx[i],e[i][j]);//lx 为顶标数组
```
## Step 2
但是，这样一看就很明显是假的，所以我们应该思考如何对点权进行调整。

这时候，我们就需要用到匹配了，在 KM 算法中，我们钦定，只有左右点权之和与该边相等的边属于匹配边，其余的都不算匹配边。

在用 bfs 匹配的过程中（注意：如果你不用 bfs 的话，有可能会 TLE 哦），如果发现一个点没有可以匹配的边了，这就说明，这样匹配是有问题的，这时，我们就要对这条路径进行松弛，对该路径上的每一个左点权减一，对每一个右点权加一。由于我们匹配时的出发点与结束点均在左边（即匹配的路径是一条增广路），因此可以保证，整个图的权值之和是降低了的。


这样做，**既保障了边权并未变动**，**还可使重新匹配的时候**，左节点可以与较小的边进行匹配，这就是 KM 算法的精髓所在。

但是，我们会发现，有可能路径上的点的两条边权值差可能会很大，加一减一效率过低，所以我们在这里就要引入 $slack$ 数组，以及 $mi$ 变量，分别来记录点权之和与边权的差值，以及这个差值的最小值.通过直接加减这个最小的差值就可以提高效率。

如果在匹配的时候发现匹配的点没有下一个匹配的点，就说明这条路径上已经匹配结束，并将该条路径上的点全部连接起来，并打上标记，并结束这次匹配。
```cpp
void link(int o){
	while(o){
		pxp=px[pre[o]],px[pre[o]]=o;
      		py[o]=pre[o],o=pxp;
	}
}
```

如果有可匹配的下一个点且下一个点未被访问，那么将这个点加入队列。
```cpp
if(!py[i]){
	link(i);
	return ;
}
if(!visx[py[i]]) q.push(py[i]); 
```

在 bfs 完一遍之后，就可以执行上面提到过的松弛操作，降低效率之后重新进行匹配，并将顶标修改后匹配且未被访问过的左节点加入队列，用来进行下一次匹配（注意：这里也要处理匹配结束的情况），直到匹配合法。
```cpp
void bfs(int o){
	fill(slack+1,slack+n+1,inf);
	memset(visx,false,sizeof(visx)),memset(visy,false,sizeof(visy));
	while(!q.empty()) q.pop();
	q.push(o);
	while(1){
		while(!q.empty()){
			t=q.front();q.pop();
			visx[t]=true;
			for(int i=1;i<=n;i++){
				if(visy[i]) continue;
				if(slack[i]>lx[t]+ly[i]-e[t][i]){
					slack[i]=lx[t]+ly[i]-e[t][i];
                    			//更新 slack
					pre[i]=t;
                    			//pre为前驱数组，即和该右节点匹配的左节点
					if(slack[i]) continue;
					visy[i]=true;
					if(!py[i]){
						link(i);
                        			//连通并打上标记
						return ;
					}
					if(!visx[py[i]]) q.push(py[i]); 
                    			//如果该节点对应的左节点为被访问则将该节点对应的左节点入队
				}
			}
		}
		mi=inf;
		for(int i=1;i<=n;i++) if(!visy[i]) mi=min(mi,slack[i]);//更新 mi
		for(int i=1;i<=n;i++){
        		//更新顶标以及 slack
			if(visx[i]) lx[i]-=mi;
			if(visy[i]) ly[i]+=mi;
			else slack[i]-=mi;
		}
		for(int i=1;i<=n;i++){
			if(!visy[i]&&!slack[i]){
            			//将为被匹配与未被访问的右节点的对应合法左节点入队
				visy[i]=true;
				if(!py[i]){
					link(i); 
					return ;
				}
				if(!visx[py[i]]) q.push(py[i]);
			}	
		}
	}
}
```
只要以每个点出发，都 bfs 一遍，那么答案就等于左右节点的顶标之和.每个点所对应的匹配的点就是 $py$ 数组中的数据。
```cpp
for(int i=1;i<=n;i++) bfs(i);
for(int i=1;i<=n;i++) ans+=lx[i]+ly[i];
cout<<ans<<"\n";
for(int i=1;i<=n;i++) cout<<py[i]<<" ";	    
```
### 最后是完整代码
#### [代码](https://www.luogu.com.cn/paste/33hnz1dk)
