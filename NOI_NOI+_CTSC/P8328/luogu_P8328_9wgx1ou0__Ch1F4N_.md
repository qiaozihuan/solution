首先问题是给边定向最小化 SCC 数目。

感受一下，如果如果你能画一条线把图分割成两个部分，则两个部分一定不能合并成一个 SCC。

所以我们猜测把相交的边合并后，联通块内可以合并为同一个SCC。

考虑构造，找到相交的若干边中最下面两条，比如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/spdb2vc5.png?x-oss-process=image/resize,m_lfit,h_340,w_450) 

定义 $rk_x$ 表示 $x$ 在其那一侧的排名。

注意到一定形如这样定向，并且定向 $11 \to 4$ 后就会把所有形如 $(x,y)$ 并且满足 $rk_x \geq rk_4$ 的所有边定向为 $x \to y$，因为此时一定有 $rk_y \leq rk_{11}$（不然就可以再调整，不满足是最下面两条的题设），所以定向为 $y \to x$ 一定被 $11 \to 4$ 偏序了。不难发现按照这个方法不断地取出最靠后的边 $(x,y)$ 定向 $y \to x$ 并将边 $(x,y)$ 删去再找出所有满足 $rk_x \leq rk_a$ 的边 $(a,b)$ 定向 $a \to b$ 即可得到一个合法构造。

对于全局的构造你发现直接使用上面的构造方法即可。求答案跑一遍 tarjan 即可。

需要注意当出现两条边端点重合时需要按照另一个端点的大小比较先后，具体可以看代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 4e5+114;
int u[maxn],v[maxn];
int a,b;
int m;
int ty[maxn],use[maxn];
priority_queue< pair<pair<int,int>,int> > A,B;//(pos,id)
void solB(int lim);
void solA(int lim){
    while(A.size()>0){
        int id=A.top().second;
        A.pop();
        if(use[id]==1) continue;
        if(u[id]<lim){
            A.push({{u[id],-v[id]},id});
            return ;
        }
        use[id]=1;
        ty[id]=0;
        solB(v[id]);
    }
} 
void solB(int lim){
    while(B.size()>0){
        int id=B.top().second;
        B.pop();
        if(use[id]==1) continue;
        if(v[id]<lim){
            B.push({{v[id],-u[id]},id});
            return ;
        }
        use[id]=1;
        ty[id]=1;
        solA(u[id]);
    }
} 
vector<int> E[maxn];
int dfn[maxn],low[maxn],dfncnt;
int stk[maxn],tp;
int vis[maxn];
int cl;
void tarjan(int u){
	dfn[u]=low[u]=++dfncnt; 
	stk[++tp]=u;
	vis[u]=1;
	for(int v:E[u]){
		if(dfn[v]==0){
			tarjan(v);
			low[u]=min(low[u],low[v]);
		}else if(vis[v]==1) low[u]=min(low[u],dfn[v]);
	}
	if(low[u]>=dfn[u]){
		cl++;
		while(stk[tp]!=u){
			vis[stk[tp]]=0;
			tp--;
		}
		vis[u]=0;
		tp--;
	}
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>a>>b;
    cin>>m;
    for(int i=1;i<=m;i++){
        cin>>u[i]>>v[i];
        A.push({{u[i],-v[i]},i});
        B.push({{v[i],-u[i]},i});
    }
    for(int i=1;i<=m;i++){
        solA(0);
    }
    for(int i=1;i<a;i++) E[i].push_back(i+1);
    for(int i=1;i<b;i++) E[i+a].push_back(i+a+1);
    for(int i=1;i<=m;i++){
        if(ty[i]==0) E[u[i]].push_back(v[i]+a);
        else E[v[i]+a].push_back(u[i]);
    }
    tarjan(1);
    if(dfn[a+1]==0) tarjan(1+a);
    cout<<cl<<"\n";
    for(int i=1;i<=m;i++) cout<<ty[i]<<" ";
    return 0;
}

```
