这题其实是 [P11294](https://www.luogu.com.cn/problem/P11294) 的加强版，不仅需要输出增删边后的直径最大和最小值，还要输出方案，但做法基本相同。

钦定 $1$ 为根，枚举删除哪条边，则一棵树变为两棵树：子树内和子树外，设其直径分别为 $A$ 和 $B$。首先发现直径最大的方式是将两棵树直径连起来，此时直径就是 $A+B+1$。而直径最小的方式是将两棵树直径中点连起来，此时直径为 $\max(A,B,\lceil \frac{A}{2}\rceil+\lceil \frac{B}{2}\rceil+1)$。

现在只需要求每个子树内直径和子树外直径即可，这在 [我的 P11294 题解](https://www.luogu.com.cn/article/s3s4gzv8) 已经讲的足够详细，这里不再赘述。

最后解决构造方案的问题。因为删除的边是枚举的，所以只要求加什么边就行了。

对于最大值，需要求子树内外的直径端点，直接对子树内外分别跑两次 DFS 求直径即可。

对于最小值则麻烦些，因为要求直径中点，所以要求直径上的所有点，需要求出直径端点后用 DFS+栈求出。

:::info[代码]
```
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int N=500005;
int n,p,d[N],md[N],h[N],dia[N],k[N],r,del,father[N],eu,ev,tv,tu,t,dst;
vector<int>g[N],v,vr;
void getd(int x,int fa){
	father[x]=fa;
	md[x]=d[x];
	for(auto i:g[x]){
		if(i!=fa){
			d[i]=d[x]+1;
			getd(i,x);
			md[x]=max(md[x],md[i]);
		}
	}
}
void DP(int x,int fa){
	int mx=-1,cm=-1;
	for(auto i:g[x]){
		if(i!=fa){
			DP(i,x);
			if(md[i]-d[i]>=mx){
				tie(mx,cm)=make_pair(md[i]-d[i],mx);
			}else cm=max(cm,md[i]-d[i]);
		}
	}
	for(auto i:g[x]){
		if(i!=fa){
			dia[x]=max(dia[x],dia[i]);
		}
	}
	dia[x]=max(dia[x],mx+1);
	dia[x]=max(dia[x],mx+cm+2);
}
void getk(int x,int fa){
	int mx=-1,cm=-1,dsm=-1;
	for(auto i:g[x]){
		if(i!=fa){
			if(md[i]-d[i]>=mx){
				tie(mx,cm,dsm)=make_tuple(md[i]-d[i],mx,cm);
			}else if(md[i]-d[i]>=cm){
				tie(cm,dsm)=make_pair(md[i]-d[i],cm);
			}else dsm=max(dsm,md[i]-d[i]);
		}
	}
	for(auto i:g[x]){
		if(i!=fa){
			if(x!=1)k[i]=k[x]+1;
			if(md[i]-d[i]==mx)k[i]=max(k[i],cm+1);
			else k[i]=max(k[i],mx+1);
			getk(i,x);
		}
	}
}
void dp(int x,int fa){
	int mx=-1,cm=-1,dsm=-1;
	for(auto i:g[x]){
		if(i!=fa){
			if(md[i]-d[i]>=mx){
				tie(mx,cm,dsm)=make_tuple(md[i]-d[i],mx,cm);
			}else if(md[i]-d[i]>=cm){
				tie(cm,dsm)=make_pair(md[i]-d[i],cm);
			}else dsm=max(dsm,md[i]-d[i]);
		}
	}
	int mxd=-1,cmd=-1;
	for(auto i:g[x]){
		if(i!=fa){
			if(dia[i]>=mxd){
				tie(mxd,cmd)=make_pair(dia[i],mxd);
			}else cmd=max(cmd,dia[i]);
		}
	}
	for(auto i:g[x]){
		if(i!=fa){
			h[i]=max(h[i],h[x]);
			if(dia[i]==mxd)h[i]=max(h[i],cmd);
			else h[i]=max(h[i],mxd);
			if(md[i]-d[i]!=mx){
				if(md[i]-d[i]!=cm){
					if(cm!=-1)h[i]=max(h[i],mx+cm+2);
				}else{
					if(dsm!=-1)h[i]=max(h[i],mx+dsm+2);
				}
			}
			else if(dsm!=-1)h[i]=max(h[i],cm+dsm+2);
			if(x!=1)h[i]=max(h[i],k[x]+1);
			if(md[i]-d[i]!=mx){
				if(mx!=-1)h[i]=max(h[i],k[x]+mx+2-(x==1));
			}
			else if(cm!=-1)h[i]=max(h[i],k[x]+cm+2-(x==1));
			dp(i,x);
		}
	}
}
void dfs(int x,int fa){
	if(x==del)return;
	if(d[x]>d[p])p=x;
	for(auto i:g[x]){
		if(i!=fa&&i!=del){
			d[i]=d[x]+1;
			dfs(i,x);
		}
	}
}
void route(int x,int fa){
	v.push_back(x);
	if(x==dst)vr=v;
	for(auto i:g[x]){
		if(i!=fa){
			route(i,x);
		}
	}
	v.pop_back();
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    d[0]=0xc0c0c0c0c0c0c0c0;
	cin>>n;
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		g[u].push_back(v);
		g[v].push_back(u);
	}
	getd(1,0);
	getk(1,0);
	DP(1,0);
	dp(1,0); // 求子树外直径 h 和子树内直径 dia
	r=0x3f3f3f3f;
	for(int i=2;i<=n;i++)r=min(r,max({h[i],dia[i],((h[i]+1)>>1)+((dia[i]+1)>>1)+1}));
	for(int i=2;i<=n;i++){ // 增删边后的直径最小值
		if(max({h[i],dia[i],((h[i]+1)>>1)+((dia[i]+1)>>1)+1})==r){
			eu=father[i];
			ev=i;
		}
	}
	p=0;
	del=eu;
	d[ev]=0;
	dfs(ev,eu); // 求子树内直径
	t=p;
	d[p]=0;
	p=0;
	dfs(t,0);
	dst=p;
	route(t,0); // 求直径上的所有点
	tu=vr[vr.size()>>1];
	p=0;
	del=ev;
	d[eu]=0;
	dfs(eu,ev); // 求子树外直径
	t=p;
	d[p]=0;
	p=0;
	dfs(t,0);
	dst=p;
	route(t,0); // 求直径上的所有点
	tv=vr[vr.size()>>1];
	cout<<r<<' '<<eu<<' '<<ev<<' '<<tu<<' '<<tv<<'\n';
	r=0;
	for(int i=2;i<=n;i++)r=max(r,h[i]+dia[i]+(i!=1));
	for(int i=2;i<=n;i++){
		if(h[i]+dia[i]+(i!=1)==r){
			eu=father[i];
			ev=i;
		}
	}
	p=0;
	del=eu;
	d[ev]=0;
	dfs(ev,eu);
	t=p;
	d[p]=0;
	p=0;
	dfs(t,0);
	tu=p;
	p=0;
	del=ev;
	d[eu]=0;
	dfs(eu,ev);
	t=p;
	d[p]=0;
	p=0;
	dfs(t,0);
	tv=p;
	cout<<r<<' '<<eu<<' '<<ev<<' '<<tu<<' '<<tv<<'\n';
    return 0;
}
```
:::
