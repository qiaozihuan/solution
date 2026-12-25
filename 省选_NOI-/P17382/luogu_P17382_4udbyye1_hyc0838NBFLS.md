## 题目大意

给一棵基环树，对于每一个点，求出这个点到距离最远的点的路程。

## 思路
看到题目，突然无端想到了这道题：[P4381 [IOI 2008] Island](https://www.luogu.com.cn/problem/P4381) 这两道题真的很像了，都是基环树上处理，区别主要就是 Island 求的是基环树的直径，而本题要求最远的点之间的距离。

容易想到我们要先找到环，这一步用拓扑排序就可以很纯良的完成了。

随后，对于环上的每个点，进行一下 $$\operatorname{dfs}$$ ，求出它最深的一个儿子到它的距离，这很容易，将其存在一个 $$d$$ 数组里。

接着，就到了重头戏，开始处理这个环了。由 Island 的思路，我们想到可以使用单调队列来进行优化。但该怎么优化呢？

我们断环为链以后，可以预处理出一个前缀路程 $$s$$ ，接着，顺时针和逆时针各跑一圈。

对于环上点 $$i$$ 和点 $$j$$ ，若走顺时针，距离为 $$s _ {j} −s _ {i}$$。

若走逆时针，距离为 $$len−(s _ {j} −s _ {i})$$。

最短路径要求距离不超过半圈，即 $$\min(s _ {j} −s _ {i},len−(s _ {j} −s _ {i})) \leq len/2$$。

**注意，代码里不要写 $$len/2$$ 要不然会炸精度，我 WA 了 inf 发才发现是这个问题。**

我们需要最大化 $$d _ {a _ {j}}+dis(i,j)$$。

顺时针时，由于 $$s _ {i}$$ 是常量，所以只需最大化 $$d _ {a _ {j}}+s_{j}$$。显然可用单调队列优化。

一番操作过后，队首元素即为当前窗口内使 $$d _ {a _ {j}}+s_{j}$$ 最大的点 $$j$$，更新 $$dis_{i}$$。

逆时针同理即可，要最大化 $$d _ {a _ {j}}-s_{j}$$。

最后再讨论一下不在环上的叶子即可，每个点的答案为 $$\max(d _ {v},dep)$$。
## 美滋滋的代码时间：
```cpp
#include<bits/stdc++.h>
#define pii pair<int,long long>
#define ll long long
#define m_p make_pair
#define pb push_back
#define fi first
#define se second
using namespace std;
int n,tot,in[300010],h[300010],f[300010],bj[300010],vis[300010],cnt,q1[600020],q2[600010];
ll d[300010],val[300010],s[600010],a[600010],len,dis[600010],ans[300010];
vector<pii>g[300010];
queue<int>q;
void topo(){//拓扑判环
	for(int i=1;i<=n;i++){
		if(in[i]==1){
			q.push(i);
			in[i]--;
		}
	}
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int i=0;i<g[u].size();i++){
			int v=g[u][i].fi;
			in[v]--;
			if(in[v]==1){
				q.push(v);
			}
		}
	}
	for(int i=1;i<=n;i++){
		if(in[i]>=2){
			bj[i]=1;
		}
	}
}
void dfs(int u,int fa){//求深度
	d[u]=0;
	for(int i=0;i<g[u].size();i++){
		int v=g[u][i].fi;
		ll w=g[u][i].se;
		if(!bj[v]&&v!=fa){
			dfs(v,u);
			ll dep=d[v]+w;
			d[u]=max(d[u],dep);
		}
	}
}
void dfs1(int u,int fa,ll dep){//处理所有的叶子
	ans[u]=max(dep,d[u]);
	ll maxn=-1,mexn=-1;
	int ms=-1;
	for(int i=0;i<g[u].size();i++){
		int v=g[u][i].fi;
		ll w=g[u][i].se;
		if(!bj[v]&&v!=fa){
			ll tmp=d[v]+w;
			if(tmp>maxn){//幻视树的直径
				mexn=maxn;
				maxn=tmp;
				ms=v;//最深的儿子是v
			}else if(tmp>mexn){
				mexn=tmp;
			}
		}
	}
	for(int i=0;i<g[u].size();i++){
		int v=g[u][i].fi;
		ll w=g[u][i].se;
		if(!bj[v]&&v!=fa){
			ll tmp=maxn;
			if(v==ms){
				tmp=mexn;
			}
			tmp=max(tmp,0ll);
			dfs1(v,u,w+max(tmp,dep));
		}
	}
}
void fh(int u,int fa,int st){//神秘找环法，我还是喜欢搜索
	vis[u]=1;
	for(int i=0;i<g[u].size();i++){
		int v=g[u][i].fi;
		ll w=g[u][i].se;
		if(v!=fa&&v==st){
			val[tot]=w;
			return;
		}if(bj[v]&&!vis[v]){
			val[tot]=w;
			h[++tot]=v;
			fh(v,u,st);
		}
	}
}
void solve(){
    for(int i=0;i<2*tot;i++){
        a[i]=h[i%tot];
        if(i!=0){
        	s[i]=s[i-1]+val[(i-1)%tot];
		}
    }
    s[2*tot]=s[2*tot-1]+val[(2*tot-1)%tot];
	len=s[tot];
    int h1=1,t1=0,h2=1,t2=0,r1=0,l2=0,r2=0;
    for(int i=0;i<tot;i++){//单调队列优化
        r1=max(r1,i+1);
        while(r1<i+tot&&2*(s[r1]-s[i])<=len){//不要写 len/2，不然精度都炸没了
            ll val=d[a[r1]]+s[r1];
            while(h1<=t1&&(d[a[q1[t1]]]+s[q1[t1]])<=val){
                t1--;
            }
            q1[++t1]=r1;
            r1++;
        }
        while(h1<=t1&&q1[h1]<i+1){
            h1++;
        }
        if(h1<=t1){
            int j=q1[h1];
            ll val=d[a[j]]+s[j]-s[i];
            if(val>dis[i]){
                dis[i]=val;
            }
        }
        l2=max(l2,i+1);
        while(l2<i+tot&&2*(s[l2]-s[i])<len){
            l2++;
        }
        r2=max(r2,l2);
        while(r2<i+tot){
            ll val=d[a[r2]]-s[r2];
            while(h2<=t2&&(d[a[q2[t2]]]-s[q2[t2]])<=val){
                t2--;
            }
            q2[++t2]=r2;
            r2++;
        }
        while(h2<=t2&&q2[h2]<l2) {
            h2++;
        }
        if(h2<=t2){
            int j=q2[h2];
            ll val=d[a[j]]+len-(s[j]-s[i]);
            if(val>dis[i]){
                dis[i]=val;
            }
        }
    }
    for(int i=0;i<tot;i++){
        ans[h[i]]=max(d[h[i]],dis[i]);
    }
    for(int i=0;i<tot;i++){
    	dfs1(h[i],0,dis[i]);
	}
}
int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++){
		int u,v;
		ll w;
		scanf("%d%d%lld",&u,&v,&w);
		g[u].pb(m_p(v,w));
		g[v].pb(m_p(u,w));
		in[u]++;
		in[v]++;
	}
	topo();
	for(int i=1;i<=n;i++){
		if(bj[i]){
			h[0]=i;
			fh(i,0,i);
			break;
		}
	}
	tot++;
	for(int i=0;i<tot;i++){
		dfs(h[i],0);
	}
	solve();
    for(int i=1;i<=n;i++){
        printf("%lld ",ans[i]);
    }
	return 0;
}
```
