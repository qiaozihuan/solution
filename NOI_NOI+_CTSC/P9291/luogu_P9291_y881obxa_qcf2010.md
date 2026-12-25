# 思路

如果正着做，即从给定序列出发，对于从大到小每位 $i$，一次操作可以让数 $i$ 前进一半，因此一个数最多操作 $\lceil\log n\rceil$ 次，总共 $n\log n$ 次，超过了限制。

正难则反，因此考虑倒着做，然后再倒序输出答案。先规定逆操作，具体地，设操作的序列（假设长度为偶数）为：
$$a_1,a_2,\dots,a_m,b_1,b_2,\dots,b_m$$
那么进行逆操作后，序列变为：
$$b_1,a_1,b_2,a_2,\dots,b_m,a_m$$
若操作的序列长度为奇数，则在尾部追加一个 $b_{m+1}$ 即可。

这个逆操作也有一个性质：若在序列上对区间 $[1,2p]$ 操作，那么原本位置为 $p$ 的数就会前进到 $2p$。观察上述定义中的 $a_m$ 的位置便可得到此性质。

那么根据这个性质继续思考。仍然是从大到小考虑每个位置 $i$，记数 $i$ 的位置为 $p$，若 $p\ne i$，那么在 $2p\le i$ 时，我们就不断对 $[1,2p]$ 进行逆操作。若操作结束后仍有 $p\ne i$，那么我们对 $[2p-i+1,i]$ 进行一次操作即可（可以看作是令 $p$ 为定义中的 $a_m$，$i$ 为定义中的 $b_m$，然后对这个区间进行操作）。

但最坏情况下这不还是 $n\log n$ 次操作的吗？是，但和最初的朴素做法有所不同。使用随机化初始化后，对于最初的朴素做法，虽然每个数的位置是均匀的，但是每个数操作次数不会因此改变，最坏还是 $\log n$ 次；而后面的做法会因为数的位置分布均匀，使得大约有二分之一的数只需要前进一次，四分之一的数只需要前进两次，八分之一的数只需要前进三次……所以每个数的平均前进次数为：
$$\sum_{k\ge1}\frac{k}{2^k}=2$$
因此这样的算法是正确的。

# 代码

::::success[AC]
```cpp
#include<bits/extc++.h>
using namespace std;
using pii=pair<int,int>;
const int N=3010;

int n;
int a[N];

int b[N],pos[N];
vector<pii> ans;

void Change(int l,int r){
    ans.push_back({l,r});
    vector<int> tmp;
    int mid=(l+r-1)/2,i=l,j=mid+1;
    for(;i<=mid&&j<=r;++i,++j){
        tmp.push_back(b[j]);
        tmp.push_back(b[i]);
    }
    if(j<=r) tmp.push_back(b[j]);
    for(i=l;i<=r;++i){
        b[i]=tmp[i-l];
        pos[b[i]]=i;
    }
}

void Solve(){
    for(int i=1;i<=n;++i) b[i]=pos[i]=i;
    mt19937 rnd(time(0));
    for(int i=1;i<=10;++i){
        int l=rnd()%n+1,r=rnd()%n+1;
        Change(min(l,r),max(l,r));
    }
    for(int i=n;i>=1;--i){
        int p=pos[a[i]];
        if(p==i) continue;
        while(2*p<=i){
            Change(1,2*p);
            p=pos[a[i]];
        }
        if(p!=i) Change(2*p-i+1,i);
    }
    reverse(ans.begin(),ans.end());
}

int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);

    cin>>n;
    for(int i=1;i<=n;++i) cin>>a[i];

    Solve();

    cout<<ans.size()<<"\n";
    for(auto& op:ans) cout<<op.first<<" "<<op.second<<"\n";
    
    return 0;
}
```

::::
