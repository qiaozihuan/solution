# [题目传送门](https://www.luogu.com.cn/problem/P7077)

# 思路：

我们把函数看作节点，调用关系看作有向边（调用连向被调用），因为没有递归调用，所以这是一个 DAG（有向无环图）。

由于乘法是区间的，所以最终每个 $a_i$ 都可以表示为 $a_i \times k +b_i$。其中 $k$ 就是函数序列中每个函数的 $mul$ 值之积，其中 $mul_i$ 的定义如下：

- $i$ 是类型 $1$ 函数：$mul_i=1$。
- $i$ 是类型 $2$ 函数：$mul_i=v$。
- $i$ 是类型 $3$ 函数：$mul_i=\displaystyle\prod_{i \rarr j}{mul_j}$。

这样 $k$ 就计算出来了。

我们接下来要计算 $b_i$，那么需要知道每个 $1$ 类函数被执行了多少次，我们记第 $1$ 类函数 $x$ 被执行的次数为 $cnt_x$，那么 $b_i=\displaystyle\sum_{T_j=1,P_j=i}v_j*cnt_j$。

先考虑没有类型 $2$ 函数的情况，我们只需要对于调用的每个函数 $i$，将 $cnt_i \larr cnt_i+1$，然后再 DAG 上递推，把父节点的 $cnt$ 推给子节点即可。最后对于每个叶子结点（类型 $1,2$ 的函数）中类型为 $1$ 的函数 $i$，将 $cnt_i*v_i$ 加给 $p_i$ 即可。

如果有类型 $2$ 函数，我们推给子节点的 $cnt$ 可能会乘上一个系数，假设我们当前遍历到节点 $u$，有 $s$ 个子节点，对于第 $i$ 个子节点 $son_i$，$u$ 对 $son_i$ 的贡献是 $cnt_u*cur$，其中 $cur=\displaystyle\prod_{j=i+1}^s mul_i$。这是因为后面函数的“乘”操作会影响到前面的函数。所以我们可以倒序遍历子节点，累乘贡献即可。

相应地，主函数中为 $sum$ 赋初值也需要累乘贡献。

也可以这样思考：序列初始为 $0$，第 $i$ 位增加 $a_i$ 作为 $n$ 个函数额外放在其他函数前执行。这样输出就不用管 $a_i \times k$ 了，只要输出 $b_i$ 即可。

代码如下：
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e6+10;
const int INF=0x3f3f3f3f;
const int mod=998244353;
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
int n,m,q,cur=1,a[N],deg[N],fun[N],p[N],v[N],ord[N],tn,mul[N],cnt[N];
vector<int> G[N];
queue<int> que;
void topo(){
	for(int i=1;i<=m;i++){
		if(!deg[i]){
            que.push(i);
        }
    }
	while(!que.empty()){
		int u=que.front();
		que.pop();
        ord[++tn]=u;
		for(int i:G[u]){
			deg[i]--;
			if(!deg[i]){
                que.push(i);
            }
		}
	}
}
void getmul(){
	for(int i=m;i>=1;i--){
		int u=ord[i];
		for(int j:G[u]){
            mul[u]=mul[u]*mul[j]%mod;
        }
	}
}
void getsum(){
	for(int i=1;i<=m;i++){
		int u=ord[i],cur=cnt[u];
		for(int j:G[u])
			cnt[j]=(cnt[j]+cur%mod)%mod,
			cur=cur*mul[j]%mod;
	}
}
signed main(){
	cin>>n;
	for(int i=1;i<=n;i++){
        cin>>a[i];
    }
	cin>>m;
	for(int i=1,op;i<=m;i++){
		cin>>op;
		if(op==1){
			cin>>p[i]>>v[i];
			mul[i]=1;
		}else if(op==2){
			cin>>v[i];
			mul[i]=v[i];
		}else{
			int c,v;
			cin>>c;
			mul[i]=1;
			while(c--){
				cin>>v;
				G[i].emplace_back(v);
				deg[v]++;
			}
		}
	}
	for(int i=1;i<=m;i++){
        reverse(G[i].begin(),G[i].end());
    }
	topo();
	getmul();
	cin>>q;
	for(int i=1;i<=q;i++){
        cin>>fun[i];
    }
	for(int i=q;i>=1;i--){
		int u=fun[i];
		cnt[u]=(cnt[u]+cur)%mod;
		cur=cur*mul[u]%mod;
	}
	getsum();
	for(int i=1;i<=n;i++){
        a[i]=a[i]*cur%mod;
    }
	for(int i=1;i<=m;i++){
		if(p[i]){
            a[p[i]]=(a[p[i]]+v[i]*cnt[i]%mod)%mod;
        }
	}
	for(int i=1;i<=n;i++){
        cout<<a[i]<<" ";
    }
	return 0;
}
```
完结撒花~
