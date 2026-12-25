# P9886 [ICPC2018 Qingdao R] Kawa Exam 题解

### 题目大意

给定一个带颜色的无向图（有自环和重边，可能不连通），求每条边断开后每个连通块中颜色出现次数的最大值之和。

### 分析

注意到题目中要求断开边后处理连通块，因此我们可以考虑先将整张图按边双进行缩点，处理出割边。对于非割边，断开它的答案就是原图的答案。
那么对于割边呢？我们发现，缩点后的连通图是一棵树，那么计算一条割边 $(u,v)$ 的答案，需要计算出这颗树中以 $v$ 节点为子树中节点的贡献加上子树外的节点的贡献。自然可以想到用 DSU ON TREE 解决。

如何计算贡献呢？因为我们要处理子树中每个颜色的个数，并且求出最大值。自然想到可以开两棵权值线段树维护子树内和子树外的情况。

需要注意的点：

1. 本题数据量较大，所以多测初始化时只需要初始化需要用的部分即可。
2. 如何处理新图上节点信息：开桶统计，然后再以 pair 形式存入 vector 中。

复杂度 $\mathcal{O}(n\log^2n)$ 线段树加启发式合并。

代码：
```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=5e5+5;

inline int read() {
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9')
    {
        if(ch=='-')
            f=-1;
        ch=getchar();
    }
    while(ch>='0' && ch<='9')
        x=x*10+ch-'0',ch=getchar();
    return x*f;
}

void write(int x) {
    if(x<0)
        putchar('-'),x=-x;
    if(x>9)
        write(x/10);
    putchar(x%10+'0');
    return;
}


int n,m,low[N],dfn[N],tarjan_index,col[N],cnt,maxn=0,a[N];
int u[N],v[N];
int num[N],siz[N],son[N],fa[N],temp_cnt[N],res[N];
int id[N],l[N],r[N],new_index,ans[N];
vector<pair<int,int>> g[N],mp[N];
vector<int> new_g[N];
stack<int> st;

struct seg_tree{
	int val[N<<2];
	void update(int rt,int l,int r,int pos,int x) {
		if(l==r) {val[rt]+=x;return;}
		int mid=(l+r)>>1;
		if(pos<=mid) update(rt*2,l,mid,pos,x);
		else update(rt*2+1,mid+1,r,pos,x);
		val[rt]=max(val[rt*2],val[rt*2+1]);
	}
}In,Out;

void tarjan(int x,int last) {
    dfn[x]=low[x]=++tarjan_index;
    st.push(x);
    for(int i=0;i<g[x].size();i++) {
        if(g[x][i].second==last) continue;
        if(!dfn[g[x][i].first]) {
            tarjan(g[x][i].first,g[x][i].second);
            low[x]=min(low[x],low[g[x][i].first]);
        }else low[x]=min(low[x],dfn[g[x][i].first]);
    }
    if(dfn[x]==low[x]) {
    	cnt++;
        col[x]=cnt;
        temp_cnt[a[x]]++;
        mp[cnt].push_back({a[x],1});
        while(st.top()!=x) {
        	if(!temp_cnt[a[st.top()]]) mp[cnt].push_back({a[st.top()],temp_cnt[a[st.top()]]});
        	temp_cnt[a[st.top()]]++;
        	col[st.top()]=cnt;
            st.pop();
        }
        for(int i=0;i<mp[cnt].size();i++) {
        	mp[cnt][i].second=temp_cnt[mp[cnt][i].first];
        	temp_cnt[mp[cnt][i].first]=0;
		}
        st.pop();
    }
}

void dfs1(int x,int last) {
	for(int i=0;i<mp[x].size();i++) {
		Out.update(1,1,maxn,mp[x][i].first,mp[x][i].second);
	}
	siz[x]=1;son[x]=0;fa[x]=last;
	l[x]=++new_index;id[new_index]=x;
	for(int i=0;i<new_g[x].size();i++) {
		if(new_g[x][i]==last) continue;
		dfs1(new_g[x][i],x);
		if(siz[new_g[x][i]]>siz[son[x]]) 
			son[x]=new_g[x][i];
		siz[x]+=siz[new_g[x][i]];
	}r[x]=new_index;
}

void dfs2(int x) {
	ans[x]=-Out.val[1];
	for(int i=0;i<new_g[x].size();i++) {
		if(new_g[x][i]==son[x]||new_g[x][i]==fa[x]) continue;
		dfs2(new_g[x][i]);
		int v=new_g[x][i];
		for(int j=l[v];j<=r[v];j++) {
			for(int k=0;k<mp[id[j]].size();k++) {
				In.update(1,1,maxn,mp[id[j]][k].first,-mp[id[j]][k].second);
				Out.update(1,1,maxn,mp[id[j]][k].first,mp[id[j]][k].second);
			}
		}
	}
	if(son[x]) {dfs2(son[x]);}
	for(int i=0;i<new_g[x].size();i++) {
		if(new_g[x][i]==son[x]||new_g[x][i]==fa[x]) continue;
		int v=new_g[x][i];
		for(int j=l[v];j<=r[v];j++) {
			for(int k=0;k<mp[id[j]].size();k++) {
				In.update(1,1,maxn,mp[id[j]][k].first,mp[id[j]][k].second);
				Out.update(1,1,maxn,mp[id[j]][k].first,-mp[id[j]][k].second);
			}
		}
	}
	for(int i=0;i<mp[x].size();i++) {
		In.update(1,1,maxn,mp[x][i].first,mp[x][i].second);
		Out.update(1,1,maxn,mp[x][i].first,-mp[x][i].second);
	}
	ans[x]+=In.val[1]+Out.val[1];
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
	memset(In.val,0,sizeof(In.val));
	int t;
	t=read();
	while(t--) {
    	n=read();m=read();
    	new_index=cnt=tarjan_index=maxn=0;
    	for(int i=1;i<=n;i++) {
    		a[i]=read();
    		low[i]=dfn[i]=l[i]=0;
    		maxn=max(maxn,a[i]);
    		g[i].clear();
    		new_g[i].clear();
    		mp[i].clear();
    	}
    	for(int i=1;i<=m;i++) {
    	    u[i]=read();v[i]=read();
    	    g[u[i]].push_back({v[i],i});
        	g[v[i]].push_back({u[i],i});
    	}
   		for(int i=1;i<=n;i++) {
        	if(!dfn[i]) tarjan(i,0);
    	}
    	for(int i=1;i<=m;i++) { 
    		if(col[u[i]]!=col[v[i]]) {
    			new_g[col[u[i]]].push_back(col[v[i]]);
    			new_g[col[v[i]]].push_back(col[u[i]]);
    		}
    	}
    	int sum=0;
    	for(int i=1;i<=cnt;i++) {
    		if(!l[i]) {
    			dfs1(i,i);
    			sum+=Out.val[1];
    			dfs2(i);
				for(int j=l[i];j<=r[i];j++) {
					int temp=id[j];
					for(int k=0;k<mp[temp].size();k++) 
						In.update(1,1,maxn,mp[temp][k].first,-mp[temp][k].second);
				}
    		}
    	}
    	for(int i=1;i<=m;i++) {
    		if(col[u[i]]==col[v[i]]) {res[i]=sum;}
    		else {
    			res[i]=sum;
    			if(fa[col[u[i]]]==col[v[i]]) res[i]+=ans[col[u[i]]];
    			else res[i]+=ans[col[v[i]]];
    		}
    	}
    	for(int i=1;i<=m;i++) {
    		write(res[i]);
    		if(i!=m) putchar(' ');
    	}
    	putchar('\n');
    }
    return 0;
}
```
