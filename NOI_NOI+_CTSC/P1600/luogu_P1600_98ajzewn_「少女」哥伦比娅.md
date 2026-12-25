# [题目传送门](https://www.luogu.com.cn/problem/P1600)

---

# 思路：

首先对于这样的树上路径问题都可以把这条路径 $(x,y)$ 拆成上行 $(x,lca)$ 和下行 $(lca,y)$ 两部分。假设一个人睁眼的时间是 $w_i$ 那么对于上行链，应该满足：$dep_x-dep_i=w_i$，然后对于下行链：$dis_{(x,y)}-(dep_y-dep_i)=w_i$ 然后移项：

$$
w_i+dep_i=dep_x\\
w_i-dep_i=dis_{(x,y)}-dep_y
$$

维护两个桶然后树上差分就好了。

但是还要注意的是，由于桶是全局的，所以应该消除子树外的节点的答案对于当前节点的影响。在统计答案时应该先算一下统计到这个点时桶的状态 $tmp$ 然后这个点真正的答案是将要离开这个点时的答案 $ans$ 与 $tmp$ 作差。

代码如下：
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int lg=20;
const int N=1e6+10;
const int INF=0x3f3f3f3f;
int read(){
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9'){
        if(ch=='-'){
            f=-1;
        }
        ch=getchar();
    }
    while(ch>='0'&&ch<='9'){
        x=x*10+ch-'0';
        ch=getchar();
    }
    return x*f;
}
void write(int x){
    if(x<0){
        putchar('-');
        x=-x;
    }
    if(x>9){
        write(x/10);
    }
    putchar(x%10+'0');
    return;
}
int dl[N<<1],ul[N<<1],ans[N],n,m,c,ca,ce,hd[N],de[N],fa[N][lg+5],hda[N],hde[N],s[N],e[N],nm[N],w[N],dis[N];
struct node{
	int to,ne;
}eg[N<<1];
struct node1{
	int id,ne;
}lp[N<<1],ep[N<<1];
void add(int x,int y){
	eg[++c].to=y;
    eg[c].ne=hd[x];
    hd[x]=c;
}
void dfs1(int u,int f){
	de[u]=de[f]+1;
	fa[u][0]=f;
	for(int i=1;i<=lg;i++){
		fa[u][i]=fa[fa[u][i-1]][i-1];
	}
	for(int i=hd[u];~i;i=eg[i].ne){
		if(eg[i].to==f){
            continue;
        }
		dfs1(eg[i].to,u);
	}
	return ;
}
int lca(int x,int y){
	if(x==y){
        return x;
    }
	if(de[x]<de[y]){
        swap(x,y);
    }
	for(int i=lg;i>=0;i--){
		if(de[fa[x][i]]>=de[y]){
            x=fa[x][i];
        }
	}
	if(x==y){
        return x;
    }
	for(int i=lg;i>=0;i--){
		if(fa[x][i]!=fa[y][i]){	
            x=fa[x][i];y=fa[y][i];
        }
	}
	return fa[x][0];
}
void adda(int id,int x){
	lp[++ca].id=id;
    lp[ca].ne=hda[x];
    hda[x]=ca;
}
void adde(int id,int x){
	ep[++ce].id=id;
    ep[ce].ne=hde[x];
    hde[x]=ce;
}
void dfs2(int u,int f){
	int dm=dl[w[u]-de[u]+N],up=ul[w[u]+de[u]];
	for(int i=hd[u];~i;i=eg[i].ne){
		if(eg[i].to==f){
            continue;
        }
		dfs2(eg[i].to,u);
	}
	ul[de[u]]+=nm[u];
	for(int i=hde[u];~i;i=ep[i].ne){
		dl[dis[ep[i].id]-de[e[ep[i].id]]+N]++;
	}
	ans[u]+=dl[w[u]-de[u]+N]-dm+ul[w[u]+de[u]]-up;
	for(int i=hda[u];~i;i=lp[i].ne){
		dl[dis[lp[i].id]-de[e[lp[i].id]]+N]--;
		ul[de[s[lp[i].id]]]--;
	}
	return ;
}
signed main(){
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		hd[i]=hda[i]=hde[i]=-1;
	}
	for(int i=1,x,y;i<=n-1;i++){
		cin>>x>>y;
		add(x,y);
		add(y,x);
	}
	dfs1(1,1);
	for(int i=1;i<=n;i++){
		cin>>w[i];
	}
	for(int i=1;i<=m;i++){
		cin>>s[i]>>e[i];
		int a=lca(s[i],e[i]);
		dis[i]=de[s[i]]+de[e[i]]-de[a]*2;
		nm[s[i]]++;
		adda(i,a);
		adde(i,e[i]);
		if(de[a]+w[a]==de[s[i]]){
            ans[a]--;
        }
	}
	dfs2(1,1);
	for(int i=1;i<=n;i++){
		cout<<ans[i]<<" ";
	}
	return 0;
}
```
完结撒花~
