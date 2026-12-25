随机跳题跳到之前赛时不会赛后也没看的题了，一看，怎么是青？！

然后立马重新开始思考，耗费 15min 会了。那我赛时，在，干什么，啊。赛后诸葛亮这一块。

---

首先这个操作很显然是把任意一个点扔到开头，做计数问题前肯定优先思考如果让我们去构造最优方案要怎么做。

这个形式很不直观，我们直接在 reverse 后的意义下考虑，于是变成初始一个连续递减的排列，每次选择一个点扔到结尾，最小化把初始排列变成指定排列的操作次数。

这个操作非常强力，显然可以用 $n$ 次操作完成目标，直接从前向后考虑目标排列的每个元素，把这个元素从原始排列里提出来扔到后面去就可以了。

显然是有多余操作的，注意到对于上面那个方案里第一个操作的元素也可以不操作，这样所有的数字都在这个元素后面排好了队，那么第一个操作的元素，也就是目标排列里的第一个元素也就自动站到了第一位。

同理的我们有，目标排列的一段单调不升的前缀，都可以通过忽视这些元素的方法来自动排序，容易发现这个方案是最优的，观察一下似乎也没有平替的方案。

会构造了，考虑计数，给出的操作序列先模拟一下，如果重复操作了一个元素或者 $m\ge n$ 那么一定是不优的。

其余部分，因为我们忽视的是单调不升的前缀，断点处一定是操作序列的第一个数字，因此必定得有一个比该数字小的数不能被操作序列选中，这里也需要判定一下无解。

直接计算贡献其实并不是容易的，我们考虑做一个单步容斥，计算任意向后扔的贡献以及操作序列把所有被限制数全部选择前提下任意向后扔的贡献，扣一下就好了。

实现的难点在于模拟读入的操作，我直接大力 `pbds` 做到 $O(n\log n)$，应该有办法做到线性吧，我不知道。

```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define int long long
#define mod 998244353
#define N 410000
int qpow(int a,int b=mod-2){
    int ans=1;
    while(b){
        if(b&1)ans=ans*a%mod;
        b>>=1;
        a=a*a%mod;
    }
    return ans;
}
using namespace std;
using namespace __gnu_pbds;
int A[N+5],inv[N+5];
int C(int n,int m){
    if(n<m)return 0;
    return A[n]*inv[m]%mod*inv[n-m]%mod;
}
bool mp[N+5];
void solve(){
    tree<int,null_type,less<int>,rb_tree_tag,tree_order_statistics_node_update>t;
    int n,m;
    cin>>n>>m;
    for(int i=1;i<=n;i++)
    t.insert(i),mp[i]=1;
    bool flg=0;
    int flc=-1;
    for(int i=1;i<=m;i++){
        int x;
        cin>>x;
        if(flc==-1)flc=x;
        if(flg)continue;
        x-=i-1;
        if(x<=0){
            flg=1;
            continue;
        }
        int qwq=*t.find_by_order(x-1);
        mp[qwq]=0;
        t.erase(qwq);
    }
    flg|=t.order_of_key(flc)==0;
    if(flg){
        cout<<"0\n";
        return;
    }
    int ans1=0,ans2=0;
    for(int i=0;i<=t.size();i++)
    ans1=(ans1+C(t.size(),i)*A[i]%mod)%mod;
    int qwq=t.order_of_key(flc);
    for(int i=0;i+qwq<=t.size();i++)
    ans2=(ans2+C(t.size()-qwq,i)*A[i+qwq]%mod)%mod;
    cout<<((ans1-ans2)%mod+mod)%mod<<'\n';
}
signed main(){
    A[0]=1;
    for(int i=1;i<=N;i++)
    A[i]=A[i-1]*i%mod;
    inv[N]=qpow(A[N]);
    for(int i=N;i;i--)
    inv[i-1]=inv[i]*i%mod;
    int t;
    cin>>t;
    while(t--)solve();
    return 0;
}
// https://generals.io/replays/ip8aKF8St?p=forgotME
// 这个是怎么能赢的 /jk
```
