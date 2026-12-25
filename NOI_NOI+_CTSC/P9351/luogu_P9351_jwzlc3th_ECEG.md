### [JOI 2023 Final] Maze题解

[第一篇题解](https://www.luogu.com.cn/article/2ebq7vol)的高度真的太妙了，也讲得很好，这里来讲一下 01bfs 的正确性。

定义操作一为：若当前高度为 $0$ 且位于白格，则可以不花费任何代价，向四连通格移动，高度仍为 $0$。

定义操作二为：若当前高度为 $0$ 且位于黑格，则可以花费 $1$ 单位的代价，向四连通格移动，并且高度变为 $N-1$。

定义操作三为：若当前高度不为 $0$，则可以不花费任何代价，向八连通格移动，高度减少 $1$。

如何满足代价（从小到大）为第一关键字，高度（从高到低）为第二关键字？

先想一想正常 01bfs 的正确性。

其实就是把 dijkstra 换了。对于最短路最小的点的出边松弛时，若边权为0，那肯定也是最短路最小的点，若为1，那其实可以想，因为上面那种操作，他会把最小的最短路长度全部便利完（后面也不会出现），然后再去弄次小的最短路长度，那说明什么？队列里顶多就两种最短路权值。

回到原问题，如何满足代价（从小到大）为第一关键字，高度（从高到低）为第二关键字？

因为当要增加代价的时候是高度为 $0$（操作二），那说明高度更大的已经没有了。推出当队列有高度大于 $0$ 的点时，那肯定当前队列全是代价一样的点，且高度只能两种（和 01bfs 差不多）。

那说明调用操作一时，只有当前代价且高度为 $0$ 和代价加一且高度最大，那放前面是绝对没有问题的。操作二同理。操作三就和正常 01bfs 一样了。

评价：妙+妙！

```cpp
signed main(){
	read(r,c,n,x1,y1,x2,y2);x1--;y1--;x2--;y2--;
	for(int i=0;i<r*c;++i)dis[i]=r*c;
	for(int i=0;i<r;++i){
		scanf("%s",jk);
		for(int j=0;j<c;++j)a[i*c+j]=(jk[j]=='.');
	}
	que.emplace_back(x1*c+y1,0);dis[x1*c+y1]=0;
	for(;que.size();){
		auto[x,high]=que.front();que.pop_front();int fi=x/c,se=x%c;
		if(vis[x])continue;
		vis[x]=1;
		if(high){
			for(int k=0;k<8;++k)if(check(fi+dx[k],se+dy[k])&&dis[x+dx[k]*c+dy[k]]>dis[x])
				dis[x+dx[k]*c+dy[k]]=dis[x],que.emplace_back(x+dx[k]*c+dy[k],high-1);
		}
		else{
			if(a[x]){
				for(int k=0;k<4;++k)if(check(fi+dx[k],se+dy[k])&&dis[x+dx[k]*c+dy[k]]>dis[x])
					dis[x+dx[k]*c+dy[k]]=dis[x],que.emplace_front(x+dx[k]*c+dy[k],0);
			}
			else{
				for(int k=0;k<4;++k)if(check(fi+dx[k],se+dy[k])&&dis[x+dx[k]*c+dy[k]]>dis[x])
					dis[x+dx[k]*c+dy[k]]=dis[x]+1,que.emplace_back(x+dx[k]*c+dy[k],n-1);
			}
		}
	}
	write(dis[x2*c+y2]);
	return 0;
}
```
