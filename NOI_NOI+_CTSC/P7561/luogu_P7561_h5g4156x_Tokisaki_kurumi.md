# [P7561](https://www.luogu.com.cn/problem/P7561)

题意：求曼哈顿距离下平面最近的 $k$ 个点对。

思路：直接做不好做，因为两个变量之间互相有影响。考虑曼哈顿距离的常见技巧：曼哈顿距离转切比雪夫距离。转换完之后发现，这就是一个二维偏序，考虑二分最小值，用 set 维护，暴力加入距离，同时为了保证复杂度，在找到 $k$ 个值之后就要跳出循环。令 $n,k$ 同阶，时间复杂度为 $O(n \log n \log V)$，10 秒时限下可以通过。详细看代码。

### code

```cpp
int n,k;
pii a[N];
multiset<pii> s;
vector<int> ans;
inline bool check(int x){
    s.clear();
    int pos=1;
    int cnt=0;
    for(int i=1;i<=n;++i){
        while(pos<=n&&a[i].fi-a[pos].fi>x) s.erase(mp(a[pos].se,pos)),++pos;//双指针维护
        auto it=s.lower_bound(mp(a[i].se-x,0));
        while(it!=s.end()&&it->fi<=a[i].se+x){
            ++cnt;
            ++it;
            if(cnt>=k) return 1;//保证时间复杂度
        }
        s.insert(mp(a[i].se,i));
    }
    return 0;
}
inline void solve(){
    read(n,k);
    for(int i=1;i<=n;++i){
        read(a[i].fi,a[i].se);
        int tx=a[i].fi,ty=a[i].se;
        a[i].fi=tx+ty;
        a[i].se=tx-ty;
    }
    sort(a+1,a+n+1);
    int l=1,r=inf<<1;
    int mid,res;
    while(l<=r){
        mid=l+r>>1;
        if(check(mid)){
            r=mid-1;
            res=mid;
        }else{
            l=mid+1;
        }
    }
    int pos=1;
    int cnt=0;
    s.clear();
    for(int i=1;i<=n;++i){
        while(pos<=n&&a[i].fi-a[pos].fi>res) s.erase(mp(a[pos].se,pos)),++pos;
        auto it=s.lower_bound(mp(a[i].se-res,0));
        while(it!=s.end()&&it->fi<=a[i].se+res){
            ++cnt;
            ans.pb(max(abs(a[i].fi-a[it->se].fi),abs(a[i].se-(it->fi))));
            ++it;
            //这里不能加入判断，因为距离不是单调的，并且这里也不会mle，因为相同距离的点最多只有O(n)个，若大于O(n)级别必然可以继续缩小区间
        }
        s.insert(mp(a[i].se,i));
    }
    sort(ans.begin(),ans.end());
    for(int i=0;i<k;++i){
        write(ans[i]);
        putchar('\n');
    }
}
```
