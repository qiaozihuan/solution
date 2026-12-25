考虑拆绝对值。将相邻两条边 $i\to j\to k$ 的边权加起来，考虑 $a_j,b_j$ 的贡献，共四种情况：

1. $(a_i-b_j)+(a_j-b_k)\to +a_j-b_j$。
1. $(a_i-b_j)+(b_k-a_j)\to -a_j-b_j$。
1. $(b_j-a_i)+(b_k-a_j)\to -a_j+b_j$。
1. $(b_j-a_i)+(a_j-b_k)\to +a_j+b_j$。

我们只需要凑出合法路径使边权关于两个端点符合情况即可，倘若此合法路径上有边权被误算为负，必然不优无需考虑。

（后文中 *. 仅作为对四种情况的编号，不属于数学公式，故未写作 LaTeX。）

考虑怎么凑合法路径，首先全 1. 和全 3. 显然合法，无 2. 4. 的话 1. 3. 不可混用，考虑 2. 和 4. 的加入。

首先绝对值必然一正一负，故而 2. 与 4. 数量相等。当存在 2. 4. 之后，1. 3. 即可同时存在，显然存在合法方案将之组合成一条合法路径。于是我们考虑初始贪心选 1. 3. 然后逐对改为 2. 4. 并实时取最大值。

若改为 2. 则贡献为 $-2\max(a_i,b_i)$，若改为 4. 则贡献为 $2\min(a_i,b_i)$，

于是开两个堆即可。特别地，若当前两堆头位置相同，则尝试取出两堆次大值然后尝试将之配对。无需判断一个 $i$ 在两个堆先后被取出的不合法情况，因为此时二者贡献和为负该情况显然更劣，再往后的所有情况就都是劣的，不会影响答案。

```cpp
const int N=1e5+5;

int n;
int a[N],b[N];

inline void Main(){
    cin>>n;
    ll s1=0,s2=0,sum=0;
    grheap<pii> p1,p2;
    rep(i,1,n)cin>>a[i]>>b[i],s1+=a[i]-b[i],s2+=b[i]-a[i],sum+=abs(a[i]-b[i]),p1.push({-2*max(a[i],b[i]),i}),p2.push({2*min(a[i],b[i]),i});
    ll ans=max(s1,s2);
    while(p1.size()){
        auto [v1,x1]=p1.top();p1.pop();
        auto [v2,x2]=p2.top();p2.pop();
        if(x1==x2){
            if(p1.empty())break;
            sum+=max(v1+p2.top().fir,v2+p1.top().fir);
            p1.pop(),p2.pop();
        }else sum+=v1+v2;
        chmax(ans,sum);
    }
    put(ans);
}
```
