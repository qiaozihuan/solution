上课的时候没学好上下界流，于是用费用流同样通过了这道题。

一般我们在使用费用流时，是**用流量来刻画限制，费用来求最优解**。本题中，限制为 $m$ 条边都至少经过一次，贡献的合并使用的是加法，无法使用流量刻画，反倒类似费用的运算。

既然如此，考虑使用费用刻画限制。第一次经过边的费用为 $1$，其余时候为 $0$，可以使用拆点实现。跑**最大费用流**，这样满足限制时费用必定为 $m$，且满足限制前每条增广路的流量都为 $1$。

增广路算法求费用流采用的是贪心思想，对于每个流量都会求出其最大的费用。因此取第一个费用为 $m$ 的流量即为所求答案。

核心代码如下：

```cpp
const int inf=1e9;
void add(int x,int y,int z,int c){
	path[++idx].val=z;
	path[idx].to=y;
	path[idx].cost=c;
	path[idx].nxt=head[x];
	head[x]=idx;
}
void _add(int x,int y,int z,int c){
	add(x,y,z,-c); add(y,x,0,c);//求最大费用，将边权取反
}
int EK(){
	int cost=0,num=0;
	while(cost!=m){ //不停增广直至所有边都被经过
		spfa();
		int mn=inf;
		for(int i=t;i!=s;i=pre[i].v){
			mn=min(mn,path[pre[i].id].val);
		}
		for(int i=t;i!=s;i=pre[i].v){
			path[pre[i].id].val-=mn;
			path[pre[i].id^1].val+=mn;
		}
		cost-=mn*dis[t]; num+=mn;
	}
	return num;
}
int main(){
	ios_base::sync_with_stdio(false);
	cin.tie(0); cout.tie(0);
	cin>>n; int cnt=n+2; s=n+1,t=n+2;
	for(int y,i=1;i<=n;++i){
		cin>>y; m+=y;
		if(y==0) _add(i,t,inf,0);
		for(int x,j=1;j<=y;++j){
			cin>>x; deg[x]++;
			_add(i,cnt+1,inf,0);
			_add(cnt+1,cnt+2,1,1);
			_add(cnt+1,cnt+2,inf,0); //拆点，区分首次经过和其余经过
			_add(cnt+2,x,inf,0);	
			cnt+=2;	
		}
	}
	for(int i=1;i<=n;++i) {
		if(deg[i]==0) _add(s,i,inf,0);
	}
	cout<<EK();
	return 0;
}

```

希望这篇题解能够帮到你！
