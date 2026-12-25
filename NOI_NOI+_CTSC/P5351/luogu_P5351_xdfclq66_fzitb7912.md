## 分析

考虑点分治。

将每条路径从重心断开分成两条子路径。若 $(x,y)$ 合法，则有：$L \le k1+k2 \le R$。将子路径边权最大值从小到大排序，就相当于求一个 $L-k2 \le k1 \le R-k2$ 的子路径数量，然后这条子路径的贡献就是 $cnt \times \max(v1,v2,\dots,v_{k2})$ 了。这个直接树状数组就行，复杂度是 $O(n \log^2 n)$ 的。

注：记得减去在同一棵子树中的两条子路径的情况和加上单独一条合法子路径的情况。

## 代码

```cpp
const int N=2e5+10;
int n,L,R;
int ne[N],e[N],h[N],w[N],idx;
int max_p[N],siz[N];
int root,Siz;
bool vis[N];
int ans;
vector<pii> v1,v2;
int tr[N];

il void add(int x,int y){
	while(x<N) tr[x]+=y,x+=x&(-x);
}
il int query(int x){
	int sum=0;
	while(x) sum+=tr[x],x-=x&(-x);
	return sum;
}
il bool cmp(pii a,pii b){
	return a.x<b.x;
}
il void add(int a,int b,int c){
	ne[++idx]=h[a],e[idx]=b,w[idx]=c,h[a]=idx;
	ne[++idx]=h[b],e[idx]=a,w[idx]=c,h[b]=idx;
}
il void dfs(int now,int fa,int dis,int Max){
	if(dis<=R)
		v2.push_back({Max,dis}),
		ans+=(dis>=L?Max:0);
	for(re int i=h[now];i;i=ne[i]){
		int j=e[i];if(j==fa||vis[j]) continue;
		if(dis+1<=R) dfs(j,now,dis+1,max(Max,w[i]));
	}
	return ;
}
il void calc(int now){
	v1.clear();
	for(re int i=h[now];i;i=ne[i]){
		int j=e[i];if(vis[j]) continue;
		v2.clear(),dfs(j,now,1,w[i]);
		sort(v2.begin(),v2.end(),cmp);
		for(auto x:v2){
			int sum;
			if(x.y>=L&&x.y<=R){
				sum=query(R-x.y);
				ans-=sum*x.x;
			}
			else if(x.y<=R){
				sum=query(R-x.y)-query(L-x.y-1);
				ans-=sum*x.x;
			}
			add(x.y,1);
		}
		for(auto x:v2){
			add(x.y,-1);
			v1.push_back(x);
		}
	}
	sort(v1.begin(),v1.end(),cmp);
	for(auto x:v1){
		if(x.y>=L&&x.y<=R){
			int sum=query(R-x.y);
			ans+=sum*x.x;
		}
		else if(x.y<=R){
			int sum=query(R-x.y)-query(L-x.y-1);
			ans+=sum*x.x;
		}
		add(x.y,1);
	}
	for(auto x:v2) add(x.y,-1);
	return ;
}
il void find(int now,int fa){
	siz[now]=1,max_p[now]=0;
	for(re int i=h[now];i;i=ne[i]){
		int j=e[i];if(j==fa||vis[j]) continue;
		find(j,now),siz[now]+=siz[j];
		max_p[now]=max(max_p[now],siz[j]);	
	}
	max_p[now]=max(max_p[now],Siz-siz[now]);
	if(max_p[root]>max_p[now]) root=now;
	return ;
}
il void work(int now){
	vis[now]=1,calc(now);
	for(re int i=h[now];i;i=ne[i]){
		int j=e[i];if(vis[j]) continue;
		Siz=siz[j],root=0,find(j,0);
		work(root);
	}
	return ;
}

il void solve(){
	n=rd,L=rd,R=rd;
	for(re int i=1,a,b,c;i<n;++i)
		a=rd,b=rd,c=rd,
		add(a,b,c);
	vis[0]=1,max_p[0]=n,root=0,Siz=n,find(1,0);
	work(root),printf("%lld\n",ans*2);
	return ;
}
```
