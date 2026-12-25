1.9 小时通关金组，你值得拥有！

考虑交换两个位置 $x,y(x<y)$ 的代价。

首先 $y-x\le K$ 时代价为 $1$。

考虑 $p\in(x,y)$，如果 $a_p=a_x$，则将 $p$ 和 $y$ 交换，再将 $p$ 和 $x$ 交换，反之同理，进而得出最小代价为 $\lceil\frac{y-x}K\rceil$。

从前往后维护始态和终态不同的位置，如果新加入的位置和之前的相同，就插入，否则选取之前的某一个与其匹配。

你会发现，这里无论选最早或最晚的与其匹配都不一定是最优的。

实际上，我们希望上取整时补的数组尽量小，也即模 $K$ 意义下的后继，使用 `std::set` 维护即可。

时间 $O(n\log n)$，空间 $O(n)$：
```cpp
int n,K;
string s,t;
set<pair<int,int> >st[2];
ll ans;
int main(){
    ios::sync_with_stdio(false),cin.tie(0);
    int i,j,k,l,r,x,y,z;ll v1,v2;
    cin>>n>>K>>s>>t;
    for(i=0;i<n;++i)
        if(s[i]!=t[i]){
            r=48^s[i];
            if(st[r].size()){
                auto it=st[r].lower_bound(mkp(i%K,0));
                if(it==st[r].end())it=st[r].begin();
                ans+=(i-it->second-1)/K+1;
                st[r].erase(it);
            }else st[!r].emplace(i%K,i);
        }
    printf("%lld\n",ans);
    return 0;
}
```
