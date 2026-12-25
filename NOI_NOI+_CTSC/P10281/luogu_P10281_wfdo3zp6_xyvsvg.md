提供一种单 $\log$ 做法。

对于考虑对于一个 $(l_i,\ r_i)$，什么样的 $(l_j,\ r_j)$ 会对他造成贡献？分讨一下：
$$case\ 1:l_j<l_i\ \wedge\ r_j\geq l_i+k_i$$

$$case\ 2:l_i\leq l_j\leq r_i-k_i\ \wedge\ r_j-l_j\geq k_i$$

分开考虑两种情况的贡献。对于第一种，我们将所有区间按左端点排序，不断将右端点加入树状数组，直接查询即可。对于第二种，我们可以将所有区间按 $r_i-l_i$ 降序排序，将所有询问按 $k_i$ 降序排序，放在同一个数组，这样便保证了对于一个询问，当前维护的区间长度都大于等于 $k_i$，于是我们将遇到区间时，将其右端点放入树状数组，遇到询问时，直接查询即可。

由于值域较大，需要离散化。由于区间自身会被统计，所以答案需要减一。

复杂度为 $O(n\log n)$，代码：


```cpp
#include<bits/stdc++.h>
using namespace std;
typedef pair<int,int> P;
typedef array<int,3> A;
typedef array<int,4> A4;
struct Fenwick
{
    int n;
    vector<int>bit;
    Fenwick(int n_)
    {
        n=n_;
        bit.resize(n+10);
    }
    void add(int i,int x)
    {
        for(;i<=n;bit[i]+=x,i+=i&-i);
    }
    int sum(int i)
    {
        int ret=0;
        for(;i;ret+=bit[i],i&=i-1);
        return ret;
    }
    int sum(int l,int r)
    {
        return sum(r)-sum(l-1);
    }
};
signed main()
{
    int n;
    cin>>n;
    vector<int>disc;
    vector<A>a(n);
    vector<int>ans(n);
    vector<P>b;
    for(auto&[x,y,k]:a)
    {
        cin>>x>>y>>k;
        disc.push_back(x);
        disc.push_back(y);
        disc.push_back(y-k);
        disc.push_back(x+k);
        b.push_back({x,y});
    }
    sort(b.begin(),b.end());
    sort(disc.begin(),disc.end());
    disc.erase(unique(disc.begin(),disc.end()),disc.end());
    auto rnk=[&](int x)
    {
        return upper_bound(disc.begin(),disc.end(),x)-disc.begin();
    };
    int m=disc.size();
    /*LS*/
    {
        Fenwick bit(m);
        vector<int>p(n);
        iota(p.begin(),p.end(),0);
        sort(p.begin(),p.end(),[&](int i,int j)
             {
                 return a[i]<a[j];
             });
        int j=0;
        for(int i:p)
        {
            auto[l,r,k]=a[i];
//            cout<<l<<' '<<r<<' '<<k<<endl;
            while(j<n&&b[j].first<l)
                bit.add(rnk(b[j++].second),1);
            ans[i]=bit.sum(rnk(l+k),m);
        }
    }
    // SEC
    {
        Fenwick bit(m);
        vector<A4>qs;
        for(int i=0;i<n;++i)
        {
            auto[l,r,k]=a[i];
            qs.push_back({i,l,r-k,k});
            qs.push_back({-1,l,-1,r-l});
        }
        sort(qs.begin(),qs.end(),[&](const A4&x,const A4&y)
             {
                 return x[3]>y[3]||x[3]==y[3]&&x[0]<y[0];
             });
        for(auto[i,x,y,d]:qs)
        {
//            cout<<i<<' '<<x<<' '<<y<<' '<<d<<endl;
            if(~i)
                ans[i]+=bit.sum(rnk(x),rnk(y));
            else
                bit.add(rnk(x),1);
        }
    }
    for(int x:ans)
        cout<<x-1<<endl;
    return 0;
}

```
