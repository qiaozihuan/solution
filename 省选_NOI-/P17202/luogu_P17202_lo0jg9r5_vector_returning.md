将会给出两个解法，第一个解法是 std 使用的解法，第二份来自验题阶段 [@Lastkismet](https://www.luogu.com.cn/user/911438) 给出的解法，我尽可能对两份做法都进行详细的说明。  

如果您希望快速会本题，建议查看第二种解法。   

特别说明，本题解使用 $F(t)$ 表示树在时刻 $t$ 的状态。  
### 引理 1  
$f_u(t)\ge f_u(t+2)$。  
::::info[点此展开证明]
对于任意一个点 $u$，以及时刻 $t$，根据 MEX 定义，其邻居节点在 $t+1$ 时刻的值必然都不可能等于 $f_u(t)$。  

然后再次根据 MEX 定义进行分析，发现既然 $t+1$ 时刻 $u$ 的邻居没有 $f_u(t)$ 这个值，那么它们的 MEX 也必然不会超过这个值。  

故得到 $f_u(t)\ge f_u(t+2)$。   
::::
### 引理 2  
假设最终字典序最小的重复时刻对是 $(x,y)$，那么 $y-x\le 2$。  

::::info[点此展开证明]  
令 $S(t)$ 表示时刻 $t$ 树的点权总和。  

由引理 $1$，得 $S(t)\ge S(t+2)$。  

然后 $F(t)=F(t+2p),S(t)=S(t+2p)$ 也是显然的，由于循环的缘故。  

假设 $y-x=p$，且 $p\ge 2$，那么 $S(x)\ge S(x+2)\ge S(x+4)\ge\cdots\ge S(x+2p)=S(x)$，由于首尾一致,故大于等于号全部取等号，故 $S(x)=S(x+2)$，再结合引理一，得出 $F(x)=F(x+2)$。  

故结论得以证明。  
::::
### STD 使用的解法   
#### 如何构造？
现在考虑构建一个结构，使得这个结果能稳定把一个点的点权维持在某个值，我们可以这样做到这一点：  
- 构建一棵树 $B_k$，让这个树的根节点的初始值为 $k$，然后让根节点连接树 $B_0,B_1,\cdots,B_{k-1}$ 的根节点。  
- 随后可以注意到 $B_k$ 的根节点的值永远为 $k$，除非施加外界干扰。

下面给一个 $B_3$ 的例子：  
![](https://cdn.luogu.com.cn/upload/image_hosting/9xxs8m0c.png?x-oss-process=image/resize,m_lfit,h_270,w_300)

但是光这样也不行，因为还需要保证不陷入循环，所以考虑添加一些扰动，我们考虑在以上基础上设计一个新的结构，能让一个点的权值在偶数时刻为 $0$，奇数时刻之间成为一个常量。  

- 构建一颗树 $D_k$，让这个树的根节点的初始值为 $0$，然后让其根节点连接 $B_0,B_1,\cdots,B_{k-1}$ 的根节点（注意，我们这里重新建出新的 $B_0,B_1,\cdots,B_{k-1}$，不和之前的冲突）。
- 在第一轮操作之后，$D_k$ 的根节点变为 $k$，$B_0$ 根节点权值变为 $1$，在第二次操作后，$D_k$ 根节点由于周围没有 $0$，又变为了 $0$，同时 $B_0$ 的根节点权值也恢复到了 $0$。
- 注意到，$D_k$ 的根节点在奇数时刻为 $k$，偶数时刻为 $0$。

给出一个 $D_3$ 的例子：  
![](https://cdn.luogu.com.cn/upload/image_hosting/gy78gdp4.png?x-oss-process=image/resize,m_lfit,h_340,w_550)

但是上述结构也只不过是两轮之后还是会重复，得构建一个真正的缓慢下降的结构。  

- 构建一棵树 $O_k$，根节点初始权值为 $k$。
- 现在仍然希望这个点在奇数偶数时刻的状态分别不同，以避免连续两轮不变直接炸了。
- 考虑构造一个方案，使得 $O_k$ 的根节点在偶数时刻权值是 $k$，奇数时刻权值为 $1$。  
- 第一步，让 $O_k$ 的根节点连接 $D_0,D_1,\cdots,D_{k-2}$ 的根节点，这样其在偶数时刻至少是 $k-1$，在奇数时刻则没有这个保证。
- 当然，这还是不够的，考虑引入一个结构，使得 $O_k$ 的根节点的 MEX 计算过程中有 $O_{k-2}$ 兜底，使得 $O_{k-2}$ 下降之后，$O_k$ 才会下降。
- 建立一个新点 $c_k$，初始权值为 $0$，让 $c_k$ 连接 $B_0,B_1,\cdots,B_{k-3},O_{k-2},O_k$ 的根节点。

给出一个 $O_3$ 的例子：  
![](https://cdn.luogu.com.cn/upload/image_hosting/64tbdj6i.png?x-oss-process=image/resize,m_lfit,h_340,w_550)
#### 为什么这样正确？    
~~用 checker 跑一遍不就行了。~~  

下面说明怎么理论证明它的正确性。  

模拟一下过程：  
- 假设 $O_{k-2}=k-2$ 仍然成立，那么时刻 $1$ 的时候，$c$ 就会先变为 $k-1$，同时 $O_k$ 变为 $1$。
- 随后时刻 $2$，$O_k$ 接收到来自 $D_0,D_1,\cdots,D_{k-2},c$ 的贡献 $0,1,2,\cdots,k-2,k-1$ 的贡献，$O_k$ 变为 $k$。
-  注意到 $O_k$ 的值就在 $k,1,k,1,\cdots$ 循环往复，$c$ 的值在 $0,k-1,0,k-1,\cdots$ 循环往复。
- 直到某一时刻 $O_{k-2}$ 降低到 $k-3$，随后的下一个奇数时刻 $c$ 才会因为邻居节点里面没有 $k-2$ 而变为 $k-2$，然后再下一轮，$O_k$ 才会因为邻居点没有 $k-1$ 的存在而变为 $k-1$；随后 $O_k$ 变为 $k-1,1,k-1,1,\cdots$ 循环往复。

总结一下得到的信息：  
- 令 $f(i)$ 表示 $O_i$ 的根节点发生一次下降所需要经历的轮次，$f(1)=2$，对于 $i\ge 3,f(i)=f(i-2)+2$，计算得到 $f(17)=18$，故 18 次操作之后，$O_{17}$ 的根节点才会产生一次下降。  
- 注意到上述每一个时刻都有点的值发生变化，故不会出现相邻状态重复。
- 另外，由于 $f_u(t+2)\le f_u(t)$，以及在 $18$ 时刻及之前，每一个时刻都会有一个递归层的关键点的值严格下降，故，前 $18$ 个时刻的状态不会重复。
- 最后，注意到当 $O_{17}$ 根节点下降一次之后，此时由于 $O_1$ 已经无法再下降，故此时所有点都没有了下降空间，故产生重复。

假设 $(x,y)$ 是最早的循环，根据上述信息得到 $y\ge 19$，结合引理二，得出 $x\ge 17$。

```cpp  
#include <bits/stdc++.h>
using namespace std;
#define FOR(i,a,b) for(auto i=(a);i<=(b);i++)
#define REP(i,a,b) for(auto i=(a);i>=(b);i--)
#define FORK(i,a,b,k) for(auto i=(a);i<=(b);i+=(k))
#define REPK(i,a,b,k) for(auto i=(a);i>=(b);i-=(k))
#define pb push_back
#define mkpr make_pair
typedef long long ll;
typedef pair<int,int> pii;
typedef pair<ll,ll> pll;
typedef vector<int> vi;
template<class T>
void ckmx(T& a,T b){
    a=max(a,b);
}
template<class T>
void ckmn(T& a,T b){
    a=min(a,b);
}
template<class T>
T gcd(T a,T b){
    return !b?a:gcd(b,a%b);
}
template<class T>
T lcm(T a,T b){
    return a/gcd(a,b)*b;
}
#define gc getchar()
#define eb emplace_back
#define pc putchar
#define ep empty()
#define fi first
#define se second
#define pln pc('\n');
#define islower(ch) (ch>='a'&&ch<='z')
#define isupper(ch) (ch>='A'&&ch<='Z')
#define isalpha(ch) (islower(ch)||isupper(ch))
template<class T>
void wrint(T x){
    if(x<0){
        x=-x;
        pc('-');
    }
    if(x>=10){
        wrint(x/10);
    }
    pc(x%10^48);
}
template<class T>
void wrintln(T x){
    wrint(x);
    pln
}
template<class T>
void read(T& x){
    x=0;
    int f=1;
    char ch=gc;
    while(!isdigit(ch)){
        if(ch=='-')f=-1;
        ch=gc;
    }
    while(isdigit(ch)){
        x=(x<<1)+(x<<3)+(ch^48);
        ch=gc;
    }
    x*=f;
}
void ioopti(){
    ios::sync_with_stdio(0);
    cin.tie(0);
}
const int n=2e5;
int ndcnt;
vector<pii> edge;
void add(int a,int b){
    edge.eb(mkpr(a,b));
}
int a[n+5];
int getchangliang(int k){
    // 创建一个权值永远为 k 的点，除非外界干扰否则不会变
    int rt=++ndcnt;
    a[rt]=k;
    FOR(i,0,k-1){
        add(rt,getchangliang(i));
    }
    return rt;
}
int getjiou(int k){
    // 奇数时刻才等于 k
    int rt=++ndcnt;
    a[rt]=0;
    FOR(i,0,k-1){
        add(rt,getchangliang(i));
    }
    return rt;
}
int getyanchi(int k){
    if(k==1){
        int x=++ndcnt,y=++ndcnt,z=++ndcnt;
        add(x,y);
        add(y,z);
        a[x]=1,a[y]=a[z]=0;
        return x;
    }
    // k>=3
    int o=++ndcnt;
    a[o]=k;
    FOR(i,0,k-2){
        add(o,getjiou(i));
    }
    int c=++ndcnt;
    a[c]=0;
    FOR(i,0,k-3){
        add(c,getchangliang(i));
    }
    add(c,getyanchi(k-2));
    add(c,o);
    return o;
}
void solve(int id_of_test){
	int rt=getyanchi(17);
    FOR(i,ndcnt+1,n){
        add(rt,i);
        a[i]=1e9;
    }
    FOR(i,1,n){
        printf("%d ",a[i]);
    }
    pln
    for(auto [u,v]:edge){
        printf("%d %d\n",u,v);
    }
}
int main()
{
	int T;
	T=1;
	FOR(_,1,T){
		solve(_);
	}
	return 0;
}
/*
1. 对题意的理解能否和样例对的上？  
2. 每一步操作，能否和自己的想法对应上？  
3. 每一步操作的正确性是否有保证？  
4. 是否考虑到了所有的 case？特别是极限数据。
5. 变量的数据类型是否与其值域匹配？
6. 时间复杂度有保证吗？
7. 空间多少 MB？  
*/
```  
### Lastkismet 的解法    
这里的符号体系和上一份解法无关。  

构建树 $O_k$，令其根节点为 $rt$，让 $rt$ 的初始权值为 $k$，然后让 $rt$ 连接 $O_{0},O_{1},\cdots,O_{k-1}$ 的根节点。    

$O_3$ 的例子：  
![](https://cdn.luogu.com.cn/upload/image_hosting/s47j0gv4.png)  

是不是有点熟悉？这不就是第一份解法的 $B_k$ 吗？作用是制造一个根节点永远恒定为 $k$ 的树，那么要它在这里有什么用？  

构建出 $O_{17}$，剩下没有使用的点全部赋值为 $0$ 然后连接到最深处的叶子节点就对了！  

注意，这里最深处的叶子，定义为 $O_{17}\rightarrow O_{16}\rightarrow O_{15}\rightarrow \cdots\rightarrow O_{1}\rightarrow O_{0}$ 的那个 $O_0$，暂时称之为 $leaf$。  

注意到时刻 $1$ 的时候，$leaf$ 变为 $2$，以及所有挂上去的额外点的值全部变为 $1$，其他点不变。  

时刻 $2$，$leaf$ 的父节点由于时刻 $1$ 的邻居的值只有 $2$，所以其值变为了 $0$。  

时刻 $3$，$leaf$ 的父节点的父节点由于时刻 $2$ 其邻居只有 $0$ 和 $3$，所以其值变为了 $1$。    

注意到对于时刻 $i+1$（其中 $i\ge 1$），$leaf$ 的 $i$ 级祖先的值变为 $i-1$。  

接下来，由于时刻 $0\sim 18$ 均有对应的一层节点第一次下降，可以得出时刻 $0\sim 18$ 未产生重复状态。    

假设 $(x,y)$ 是最早的循环，根据上述信息得到 $y\ge 19$，结合引理二，得出 $x\ge 17$。
```cpp
#include <bits/stdc++.h>
using namespace std;
#define FOR(i,a,b) for(auto i=(a);i<=(b);i++)
#define REP(i,a,b) for(auto i=(a);i>=(b);i--)
#define FORK(i,a,b,k) for(auto i=(a);i<=(b);i+=(k))
#define REPK(i,a,b,k) for(auto i=(a);i>=(b);i-=(k))
#define pb push_back
#define mkpr make_pair
typedef long long ll;
typedef pair<int,int> pii;
typedef pair<ll,ll> pll;
typedef vector<int> vi;
template<class T>
void ckmx(T& a,T b){
    a=max(a,b);
}
template<class T>
void ckmn(T& a,T b){
    a=min(a,b);
}
template<class T>
T gcd(T a,T b){
    return !b?a:gcd(b,a%b);
}
template<class T>
T lcm(T a,T b){
    return a/gcd(a,b)*b;
}
#define gc getchar()
#define eb emplace_back
#define pc putchar
#define ep empty()
#define fi first
#define se second
#define pln pc('\n');
#define islower(ch) (ch>='a'&&ch<='z')
#define isupper(ch) (ch>='A'&&ch<='Z')
#define isalpha(ch) (islower(ch)||isupper(ch))
template<class T>
void wrint(T x){
    if(x<0){
        x=-x;
        pc('-');
    }
    if(x>=10){
        wrint(x/10);
    }
    pc(x%10^48);
}
template<class T>
void wrintln(T x){
    wrint(x);
    pln
}
template<class T>
void read(T& x){
    x=0;
    int f=1;
    char ch=gc;
    while(!isdigit(ch)){
        if(ch=='-')f=-1;
        ch=gc;
    }
    while(isdigit(ch)){
        x=(x<<1)+(x<<3)+(ch^48);
        ch=gc;
    }
    x*=f;
}
void ioopti(){
    ios::sync_with_stdio(0);
    cin.tie(0);
}
const int maxn=2e5+5;
int ndcnt;
vector<pii> edge;
int a[maxn];
int dfs(int v){
    int cur=++ndcnt;
    a[cur]=v;
    FOR(i,0,v-1){
        edge.eb(cur,dfs(i));
    }
    return cur;
}
void solve(int id_of_test){
	dfs(17);
    int tmp=ndcnt;
    while(edge.size()+1<200000){
        int u=++ndcnt;
        edge.eb(mkpr(u,tmp));
    }
    FOR(i,1,200000){
        printf("%d ",a[i]);
    }
    pln
    for(auto [u,v]:edge){
        printf("%d %d\n",u,v);
    }
}
int main()
{
	int T;
	T=1;
	FOR(_,1,T){
		solve(_);
	}
	return 0;
}
/*
1. 对题意的理解能否和样例对的上？  
2. 每一步操作，能否和自己的想法对应上？  
3. 每一步操作的正确性是否有保证？  
4. 是否考虑到了所有的 case？特别是极限数据。
5. 变量的数据类型是否与其值域匹配？
6. 时间复杂度有保证吗？
7. 空间多少 MB？  
*/
```
### 致谢  
- 首先特别感谢 [@tanruiqing](https://www.luogu.com.cn/user/1421954) 创建了本题的第一个 idea，这道题是他的 idea 的数据生成器。  

- 原本他的 idea 是用于比赛的，可惜 $O(\log n)$ 时刻进入循环的证明被推翻了，这个 idea 也被迫弃用。  

- 我相信出题组其他成员也在同一时间考虑了创建本题，比如 [@祺祺爱棋Thomas
](https://www.luogu.com.cn/user/1267385) 构造出了轮次为 6 的解，[@Register_int](https://www.luogu.com.cn/user/406941) 也在全程进行思考和讨论，不过恰好由我完成了本题。  

### 最后的挑战性问题    
由于小猫只构造出了让章鱼的代码运行 $O(n\log n)$ 的时间的数据，所以小猫还是输了，让出了所有的猫粮。  

我们出题组（算上审核员 Register_int）没人成功证明本题的操作轮数上限就是 $O(\log n)$，希望有人能研究这个问题，帮助小猫在下一轮比较中获得胜利。  

下面给出我对于操作轮数上限不超过 $O(n)$ 的证明：  
::::info[点此展开证明。]
由于 $f_{u}(t)\ge f_{u}(t+2)$。  

每隔两轮，只要不循环，那么点权总和必然减去至少 $1$。  

注意到第一轮操作之后，每个点的点权小于等于这个点的度数。  

故第一轮操作后的点权总和不会超过 $\sum\limits_{u}deg_u=2(n-1)$。    

奇数轮和偶数轮分别能保证 $O(n)$ 轮总和严格下降，一旦出现某两轮总和没有下降，根据 $f_u(t)\ge f_u(t+2)$，这两轮形成了重复，故最多 $O(n)$ 轮就会产生重复。
::::
