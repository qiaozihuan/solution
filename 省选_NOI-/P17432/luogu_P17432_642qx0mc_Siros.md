卡常卡了好久。

由于有走过一条边不能立即走它的反向边这一限制，故先考虑拆一下边，将无向边拆为两条有向边。

点是可以重复走的，我们考虑 dp。定义状态：$f_{i,j}$ 表示路径最后一条边是 $i$，路径长度是 $j$。

然后有一个比较重要的观察就是，设 $n$ 到 $1$ 的最短路为 $W$。若 $W \ge t$，那么 $W$ 就是最优的，否则就有 $\lvert t-W \rvert \le t$，即 $0 \le W \le 2t$。这确定了我们 dp 的范围。

实现大致是先建一个 vector 存每一层要更新的状态，枚举路径长度 $i$，若状态没被访问过则将除了来时那条边的反边以外的所有边进行转移操作。若第二次访问到这个状态并且走的不是同一条边，那么此时只要更新之前还没更新的那一条边就好了。第三次访问时所有状态都已转移过，在操作是没意义的。代码实现大致是这样：

```cpp
if(vis2[v]!=i){
  vis2[v]=i;//vis2 是否访问过该状态
  fir[v]=j;//fir 第一次走到当前状态的边
  for(int k:out[v]){//枚举出边
    if(k==(j^1)) continue;
    if(i+val[k]<=(t<<1)){
      add2(k,i+val[k]);//更新操作
    }
  }
}else if(fir[v]!=-1&&fir[v]!=j){
  int k=fir[v]^1;//还未走的边
  fir[v]=-1;
  if(i+val[k]<=(t<<1)){
    add2(k,i+val[k]);
  }
}
```

这样每个状态至多被操作两次，保证了 $O(mt)$ 的复杂度。

更新操作就是当这条边指向的点是 $1$ 时，那么就更新 $l$ 和 $r$ 的值。否则将状态加入下一层。

若 $l$ 没有答案，则最优方案就是 $n \to 1$ 的最短路。跑一边 dijkstra 即可。

时间复杂度是 $O(m \log n + mt)$，空间复杂度 $O(mt)$。

整体思路就是这样。但是非常卡常啊。首先 dp 数组直接开会炸空间，要用 bitset 优化一下。然后若找到 $i>t$ 的答案就可以直接输出，因为 $i$ 是从小到大枚举的，如果你找到了那就是最优解。然后节省空间每走完一层就将那层的内存释放。还有搜到 $W=t$ 直接输出 $0$。

这样还卡不过去，然后就想到将 dp 数组两维交换一下就过了。原理大概是是内存访问更加连续之类的，在天降之物一题中也用到过类似的优化。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
#define pb push_back
#ifdef ONLINE_JUDGE
static char buf[4500000],*p1=buf,*p2=buf;
#define getchar() p1==p2&&(p2=(p1=buf)+fread(buf,1,4500000,stdin),p1==p2)?EOF:*p1++
#endif
inline int read(){
    int x=0,f=1;
    char ch=getchar();
    if(ch=='-') f=-1;
    while(ch<'0'||ch>'9') ch=getchar();
    while(ch>='0'&&ch<='9') x=(x<<1)+(x<<3)+ch-'0',ch=getchar();
    return x*f;
}
int n,m,t,l=-0x3f3f3f3f,r=0x3f3f3f3f;
const int ri=2005,ru=2e5+5;
bitset<ru<<1> vis[ri];
int tot=-1,to[ru<<1],val[ru<<1];
int vis2[ru],fir[ru];
ll dis[ru];
vector<int> tong[ri],out[ru];
inline void add(int u,int v,int w){
	to[++tot]=v;
	val[tot]=w;
	out[u].pb(tot);
	to[++tot]=u;
	val[tot]=w;
	out[v].pb(tot);
}
inline void add2(int u,int val){
	if(vis[val][u]) return;
	vis[val][u]=1; 
	tong[val].push_back(u);
	if(to[u]==1){
		if(val<=t) l=max(l,val);
		else r=min(r,val);
        if(l==t){
            puts("0"); exit(0);
        }
	}
}

struct node{
	ll u,dis;
	bool operator<(const node &t)const{
		return t.dis<dis; 
	}
};

void dijkstra(int s){
	priority_queue<node> q;
	for(int i=1;i<=n;i++) dis[i]=1e18;
	q.push({s,0});
	memset(vis2,0,sizeof vis2);
	dis[s]=0;
	while(q.size()){
		int u=q.top().u;
		q.pop();
		if(vis2[u]) continue;
		vis2[u]=1;
        if(u==1) break;
		for(int i:out[u]){
			int v=to[i],w=val[i];
			if(dis[v]>dis[u]+w){
				dis[v]=dis[u]+w;
				q.push({v,dis[v]});
			}
		}
	}
}

int main(){
    memset(vis2,-1,sizeof vis2);
    n=read(),m=read(),t=read();
    if(n==1){
        printf("%d\n",t);
        return 0;
    }
    for(int i=1,u,v,w;i<=m;i++){
    	u=read(),v=read(),w=read();
        add(u,v,w);
	}
	for(int i:out[n]){
		if(val[i]<=(t<<1))
			add2(i,val[i]);
	}
	for(int i=0;i<=(t<<1);i++){
		for(int k=0;k<tong[i].size();k++){
            int j=tong[i][k];
			int v=to[j];
			if(v==1){
				if(i>t){
			        if(l==-0x3f3f3f3f) printf("%d\n",i-t);
			        else printf("%d\n",min(t-l,i-t));
			        return 0;
			    }
			    continue;
			}
			if(vis2[v]!=i){
				vis2[v]=i;
				fir[v]=j;
				for(int k:out[v]){
					if(k==(j^1)) continue;
					if(i+val[k]<=(t<<1)){
						add2(k,i+val[k]);
					}
				}
			}else if(fir[v]!=-1&&fir[v]!=j){
				int k=fir[v]^1;
				fir[v]=-1;
				if(i+val[k]<=(t<<1)){
					add2(k,i+val[k]);
				}
			}
		}
        vector<int>().swap(tong[i]);
	}
	if(l==-0x3f3f3f3f){
		dijkstra(n);
		printf("%lld\n",dis[1]-t);
		return 0; 
	}
	printf("%lld\n",min(t-l,r-t));
    return 0;
}
```
