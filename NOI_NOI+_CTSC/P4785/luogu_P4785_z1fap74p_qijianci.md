#### 不同于记忆化搜索的一种解法，轻松跑到最优解。

今天模拟赛考了这题，但因为细节写挂了没调出来，写篇题解来总结一下。

题意大致为给定一个序列 $a$，从 $1$ 到 $n-1$ 顺序操作，每次可以交换 $a_{i+1}$ 和  $a_{\lfloor \frac {(i+1)} {2} \rfloor}$ 的值，要求最后序列的字典序最小。

首先我们可以观察到交换只能是 $a_i$ 与 $a_{2i}$ 交换， $a_{i}$ 与 $a_{2i+1}$ 交换，所以我们可以依据这一点建立一棵类似于线段树的二叉树。然后继续可观察得到父亲 $A$ 与儿子节点 $B$、$C$ 之间只可能有这几种关系。

>  $A$ 比 $B$，$C$ 都要小。
>
> 那么 $A$ 不与 $B$，$C$ 交换。

>  $B$ 比 $A$，$C$ 都要小。
>
> 那么 $A$，仅与 $B$，交换。

> $C$ 比 $A$，$B$ 都要小。
>
> 那么，$B$ 在父节点，子结点 $A$，$C$，可以互换位置。

前两种都是唯一的，麻烦的只有第三种。

~~当然可以记忆化搜索，状态数是 $n\log n$ 的。~~

但是我选择了更聪（tang）明（shi），的做法，观察到树高是 $\log_n$ 的，所以我们对于第三种我们可以先随便放，要求值的时候暴力跳父亲去找最小值即可。

应该有很多种实现方式，我的实现方式是记一个数组 $a$ 表示这个节点是由哪个节点走过来的，数组 $v$ 的值 $2$ 表示当前节点的儿子不能交换且不能从上面走下来，$1$ 表示当前节点可以从上面走下来但儿子不能交换，$0$ 表示当前节点儿子能交换且能从上面走下来，然后两个节点交换时他们子树内能从他们走到的点的 $a$ 值暴力改即可，可以想象这样的点应该是一条链，所以总时间复杂度也是 $n\log^2 n$ 的，能过，而且事实上跑得很快。

要注意儿子交换时哪个是可以上面走下来的，哪个是不行的，我在这卡了好久。

~~代码不好写，细节很多，慢慢调吧。~~

```
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5;
int n,a[N],ans[N],now[N],v[N];
bool ck(int x){return now[a[x]]==a[x];}
inline int read(){
	char a=getchar_unlocked();
	int x=0,y=1;
	while(a<'0'||a>'9'){if(a=='-')y=-1;a=getchar_unlocked();}
	while(a>='0'&&a<='9'){
		x=(x<<3)+(x<<1)+a-'0';
		a=getchar_unlocked();
	} return x*y;
}
int sol(int x,int res=2e9){
    int fa=x>>1;
    while(fa){
        if(v[fa]==2)break;
        if(v[fa]&&a[x]!=a[fa])break;
        if(!v[fa]&&a[x]!=a[fa]&&!ck(x^1))break;
        if(!v[fa]&&ck(x^1))res=min(res,a[x^1]);
        fa>>=1,x>>=1;
    } return res;
}
void dfs(int x,int val){
    if(x*2<=n&&a[x<<1]==a[x])dfs(x<<1,val);
    if(x*2+1<=n&&a[x<<1|1]==a[x])dfs(x<<1|1,val);
    a[x]=val;
}
void re(int x,int mn){
    int fa=x>>1,t;
    if(mn==now[a[x]])return;
    while(fa){
        if(!v[fa]&&now[a[x^1]]==mn){
            v[fa]=1+(a[fa]!=a[x]);
            t=a[x],dfs(x,a[x^1]),dfs(x^1,t);break;
        } if(!v[fa]&&a[x]!=a[fa])t=a[x],dfs(x,a[x^1]),dfs(x^1,t),v[fa]=2;
        fa>>=1,x>>=1;
    }
}
signed main(){
    ios::sync_with_stdio(false);
    int i,j,k,l,r,x,y,z;
    // cin>>n;
    n=read();
    for(i=1;i<=n;++i)a[i]=read(),now[i]=i;
    for(i=1;i<=n;++i){
        x=i<<1,y=x+1,l=sol(i),r=now[a[i]],z=min(l,r);
        if(x<=n&&y<=n){    
            if(z<min(a[x],a[y]))
                ans[i]=z,re(i,z),now[a[i]]=2e9,v[i]=2;
            else {
                ans[i]=min(a[x],a[y]);
                if(a[x]>a[y])a[y]=a[x];
                else v[i]=1; a[x]=a[i];
            }
        } else if(x<=n){
            if(z<a[x])
                ans[i]=z,re(i,z),now[a[i]]=2e9,v[i]=2;
            else ans[i]=a[x],a[x]=a[i],v[i]=1;
        } else ans[i]=z,re(i,z),now[a[i]]=2e9,v[i]=2;
    } for(i=1;i<=n;++i)printf("%d ",ans[i]);puts("");
    return 0;
}
```
