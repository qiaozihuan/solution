# [P14222](https://www.luogu.com.cn/problem/P14222)

题意：有两个机器人，初始位置任意。有 $n$ 个硬币，在 $t_{i}$ 时出现在 $x_{i}$，只会出现一瞬间，机器人有一个速度 $v$， 设当前位置为 $\operatorname{pos}$，一秒内可以移动到 $[\operatorname{pos}-v,\operatorname{pos}+v]$，求接到所有硬币的最小 $v$。

思路：首先 $v$ 显然具有单调性，所以考虑二分 $v$。考虑每一个关键时间点 $t$，一定是一个机器人在硬币的位置，另一个机器人的位置是一个区间。所以我们维护这个区间的左右边界。对于一个新硬币，分类讨论一下：

1. 点和区间都可以接到，我们不确定用哪种方式接，所以 $l=\min(l-d,a_{i-1}-d),r=\max(r+d,a_{i-1}=d)$。
2. 只有点可以接到，$l=l-d,r=r+d$。
3. 只有区间可以接，$l=a_{i-1}-d,r=a_{i-1}=d$。
4. 都无法接到，无解。
   然后这道题就做完了，时间复杂度 $O(n\log n)$。

### code

```cpp
int n;
struct node{
    int t;
    ll x;
    bool operator < (const node &a) const{
        return t<a.t;
    }
}a[N];
inline bool check(int v){
    int pos=1;
    ll l=1,r=inf;
    for(int i=2;i<=n;++i){
        ll T=a[i].t-a[i-1].t;
        ll d=T*v;
        bool x=(abs(a[pos].x-a[i].x)<=d);
        bool y=(a[i].x>=l-d)&&(a[i].x<=r+d);
        if(x&&y){
            l=min(l-d,a[pos].x-d);
            r=max(r+d,a[pos].x+d);
        }else if(x){
            l=l-d,r=r+d;
        }else if(y){
            l=a[pos].x-d,r=a[pos].x+d;
        }else{
            return false;
        }
        l=max(1ll,l),r=min(inf,r);
        pos=i;
    }
    return 1;
}
inline void solve(){
    read(n);
    for(int i=1;i<=n;++i) read(a[i].t,a[i].x);
    sort(a+1,a+n+1);
    int l=0,r=inf;
    int mid,res=-1;
    while(l<=r){
        mid=l+r>>1;
        if(check(mid)) {
            res=mid;
            r=mid-1;
        }else l=mid+1;
    }
    write(res);
    putchar('\n');
}
```
