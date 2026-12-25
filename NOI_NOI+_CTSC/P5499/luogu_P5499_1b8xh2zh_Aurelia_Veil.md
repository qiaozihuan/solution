# 题解：P5499 \[LnOI2019] Abbi 并不想研学

简单题，但是不好调~~这代码可调四我了~~。

## 分析

这公式有点难懂，具体意思是每一个节点的权值为**轻儿子重链的权值**的和或积，于是我们得知这个节点只会被轻儿子的重链影响，与自身的重儿子重链无直接关联。

### 1. 操作三

为什么先看操作三，因为它决定了我们要维护什么。

注意到要输出重链的权值和与积，于是我们归纳一下一共要维护的有三类：

1. 当前节点所在重链的所有节点的权值和；
2. 当前节点所在重链的所有节点的权值积；
3. 当前节点的权值。

### 2. 操作二

如果我们直接切换节点的符号，我们就要重新计算该节点的值，并更新其余的会受影响的节点的值，这显然会超时。于是我们不为节点维护单一权值，而是同时**维护每个非叶节点的轻儿子重链的权值和与轻儿子重链的权值积**，操作二只需要修改当前节点的符号，后续的取值可以直接依照目前节点的符号进行取值即可，可以将这个操作优化成 $O(1)$ 的时间复杂度。

### 3. 操作一

我们可以思考：如果要修改节点 $u$，那么这次修改会影响哪些节点和重链？

影响分为两种：

- 直接影响：节点 $u$ 的权值和这个节点所在的重链的权值和与积肯定会变，这是显然的。
- 间接影响：因为每个非叶节点的权值都会被自己的轻儿子的重链所决定，因此节点 $u$ 的链头的父亲节点 $x$（属于下一个重链）的权值会受影响，进而节点 $x$ 所在的重链的权值和与积、节点 $x$ 所在重链的链头的父亲节点也会被间接影响。以此类推。

从中得出，我们可以从修改节点向上修改，直到根节点或没有有效轻儿子的节点为止。

可以看出，修改节点 $u$ 后，影响范围存在明确的传递路径

最后，在更新过程中，对于权值和的修改，我们直接通过“减去旧值、加上新值”实现抵消与更新；对于权值积的修改，由于模运算下没有直接的除法，我们只能通过预处理逆元，将“除以旧值”转化为“乘以旧值的逆元”，再乘以新值完成更新。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod=99991;
const int N=1e6+111;
int n,m;
vector<int>g[N];
int tp[N],son[N];
int siz[N],fa[N];
#define int long long
int a[N],pr[N];
//pr[u]：存储节点u的旧权值，用于更新时抵消旧贡献
int sum1[N],sum2[N],thi1[N],thi2[N];
//sum1[u]：u所在重链的所有节点权值和（以链头为标识存储）
//sum2[u]：u所在重链的所有节点权值积（以链头为标识存储）
//thi1[u]：u的所有轻儿子重链的权值和
//thi2[u]：u的所有轻儿子重链的权值积
int inv[mod+11];
//修改需要逆元
bool f[N];
//f:修改操作时是否要修改该节点的值
int lthi(int u){//封装求权值
    if(siz[u]==1){
        return a[u];
    }
    if(a[u]==0){
        return thi1[u];
    }
    return thi2[u];
}
void dfs1(int u,int dad){
	siz[u]=1;
	fa[u]=dad;
	int maxx=-1,maxi=-1;
	for(int i=0;i<g[u].size();i++){
		int v=g[u][i];
		if(v==dad){
			continue;
		}
		dfs1(v,u);
		siz[u]+=siz[v];
		if(siz[v]>maxx||(siz[v]==maxx&&v<maxi)){
			maxi=v;
			maxx=siz[v];
		}
	}
	son[u]=maxi;
}
void dfs2(int u,int dad,int top){
    sum1[u]=thi1[u]=0;
    sum2[u]=thi2[u]=1;
	tp[u]=top;
    if(siz[u]==1){//若为叶子节点
        pr[u]=sum1[u]=sum2[u]=thi1[u]=thi2[u]=a[u];//赋值
        f[u]=1;//可以修改
        return;
    }
	if(son[u]!=-1){
		dfs2(son[u],u,top);
        (sum1[u]+=sum1[son[u]])%=mod;
        (sum2[u]*=sum2[son[u]])%=mod;//赋值
	}
    bool fl=0;
	for(int i=0;i<g[u].size();i++){
		int v=g[u][i];
		if(v==dad||v==son[u]){
			continue;
		}
        fl=1;
		dfs2(v,u,v);
        (thi1[u]+=sum1[v])%=mod;
        (thi2[u]*=sum2[v])%=mod;//赋值
	}
    int now=lthi(u);
    pr[u]=now;
    if(!fl){//没有轻儿子，当前节点权值不加入重链和 
        return;
    }
    (sum1[u]+=now)%=mod;//一定要有轻儿子才可以赋值
    (sum2[u]*=now)%=mod;
    f[u]=1;//可以修改
}
void modiup(int u){
    while(f[u]){
        int pre=pr[u];//旧（修改前）的值
        pr[u]=lthi(u);
        int net=pr[u];//新（修改后）的值
        u=tp[u];//找到链头
        (sum1[u]=sum1[u]-pre+net+mod)%=mod;//修改
        (sum2[u]=sum2[u]*inv[pre]%mod*net)%=mod;//修改
        if(u==1){
            break;
        }
        u=fa[u];//找到链头的父亲
        (thi1[u]=thi1[u]-pre+net+mod)%=mod;//修改
        (thi2[u]=thi2[u]*inv[pre]%mod*net)%=mod;//修改
    }
}
signed main(){
	scanf("%d%d",&n,&m);
	for(int i=2;i<=n;i++){
		int x;
		scanf("%lld",&x);
		g[x].push_back(i);
		g[i].push_back(x);
	}
	for(int i=1;i<=n;i++){
		scanf("%lld",&a[i]);
	}
	inv[1]=1;
	for(int i=2;i<=mod;i++){//逆元
		inv[i]=(mod-mod/i)*inv[mod%i]%mod;
	}
	dfs1(1,0);
	dfs2(1,0,1);
    while(m--){
        int op;
        scanf("%lld",&op);
        if(op==1){
            int x,y;
            scanf("%lld%lld",&x,&y);
            a[x]=y;
            modiup(x);//向上更新受影响的节点与重链
        }else if(op==2){
            int x;
            scanf("%lld",&x);
            a[x]=1-a[x];
            modiup(x);//向上更新受影响的节点与重链
        }else{
            int x;
            scanf("%lld",&x);
            printf("%lld %lld\n",sum1[tp[x]],sum2[tp[x]]);
        }
    }
	return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/256127496)
