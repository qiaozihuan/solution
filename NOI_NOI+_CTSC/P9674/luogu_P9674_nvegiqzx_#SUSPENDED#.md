## 思路
分类讨论。

只有 $1$ 个区间的时候输出 $1$。

只有两个区间的时候，只有三种情况：包含，相离，相交。可以推出一个数学式子计算相交和相离的情况下的答案，我们用 $\operatorname{getans}(l_1,r_1,l_2,r_2)$ 表示。那么包含的情况的答案则可以通过容斥原理，假设 $[l_1,r_1]$ 是小的区间，则 $\operatorname{getans}(l_1,r_1,l_2,r_2)+\operatorname{getans}(l_2,r_2,l_1,r_1)-\operatorname{getans}(l_1,r_1,l_1,r_1)$ 得到。

接下来我们考虑其他情况：

假设现在对于所有区间，其最小的左端点位置为 $minl$，由第一个区间提供，最大的右端点位置为 $maxr$，也由第一个区间提供，那么对于剩下的其他 $n−1$ 个区间，可以计算他们的最小值 $secl$ 和他们的最大值 $secr$，答案就是上面两个区间包含的情况的答案。

如果 $minl$ 和 $maxr$ 由不同的区间提供，也就是分别由第一个和第二个区间提供。那么还是同样求出其他 $n−2$ 个区间的 $secl$ 和 $secr$。

接下来，分几种情况讨论：

1. 两个端点一个在 $[minl,maxr]$ 之中，另一个在 $[secl,secr]$ 之中，这种情况完全可以取到，利用计算包含的函数计算。

2. 两个端点都在 $[minl,secl−1]$ 之中，这个情况可以发现，左端点一定是由第一个区间和其他某个区间的并构成，因此能取到 $[minl,secl−1]$ 的全集。而右端点只能由第二个区间获得，因为其他区间碰不到 $secl−1$ 以及之前。所以可以利用相交或者包含的那个函数计算。

3. 两个端点都在 $[secr+1,maxr]$ 之中，这个情况和情况2对称。

4. 左端点在 $[minl,secl−1]$，右端点在 $[secr+1,maxr]$。这时候，如果有 $n\le4$，那么总是可以把第一个区间和其他区间合并，第二个区间和其他区间合并，于是左右端点能取到所有情况，利用相离的计算即可。否则 $n=3$，此时可以选择将左端点和其他区间合并，再将右端点和其他区间合并，分别计算结果，然后再减去算重的部分。


## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 105000;
struct node{
    int l,r;
}p[maxn];
long long calc(int l1,int r1,int l2,int r2){
    if(l1 > r1) return 0;
    if(l2 > r2) return 0;
    if(r1 < l2){
        return 1ll*(r1-l1+1)*(r2-l2+1);
    }else{
        r1 = min(r1,r2);
        l2 = max(l2,l1);
        if(l1 > r1) return 0;
        if(l2 > r2) return 0;
        return 1ll*(l2-l1)*(r2-l2+1)+1ll*(r1-l2+1)*(r2-l2+r2-r1)/2;
    }
}
int main(){
    int t;
    cin >> t;
    while(t--){
        int n;
        cin >> n;
        for(int i=1;i<=n;i++) cin >> p[i].l >> p[i].r;
        if(n == 1){cout<<1<<endl;continue;}
        int samepos = 0;
        int minnl = 1e9,ps1 = 0,maxxr = -1e9,ps2 = 0;
        for(int i=1;i<=n;i++){
            if(p[i].l < minnl && p[i].r > maxxr){
                ps1 = i,minnl = p[i].l;
                ps2 = i,maxxr = p[i].r;
            }else{
                if(p[i].l < minnl){
                    ps1 = i;
                    minnl = p[i].l;
                }else if(p[i].r > maxxr){
                    ps2 = i;
                    maxxr = p[i].r;
                }
            }
        }
        if(ps1 == ps2){
            samepos = 1;
            swap(p[1],p[ps1]);
        }else{
            if(ps2 == 1 && ps1 == 2){
                swap(p[1],p[2]);
            }else if(ps2 == 1){
                swap(p[1],p[2]);
                swap(p[ps1],p[1]);
            }else{
                swap(p[1],p[ps1]);
                swap(p[2],p[ps2]);
            }
        }
        if(n == 2 && !samepos){
            cout<<calc(p[1].l,p[1].r,p[2].l,p[2].r)<<endl;
            continue;
        }
        int secl = 1e9,secr = -1e9;
        int st = (samepos == 1?2:3);
        for(int i=st;i<=n;i++){
            secl = min(secl,p[i].l);
            secr = max(secr,p[i].r);
        }
        long long p1 = calc(minnl,maxxr,secl,secr)+calc(secl,secr,minnl,maxxr)-calc(secl,secr,secl,secr);
        if(samepos == 1){
            cout<<p1<<endl;
        }else{
            p1 += calc(minnl,secl-1,p[2].l,secl-1);
            p1 += calc(secr+1,p[1].r,secr+1,maxxr);
            if(n >= 4){
                p1 += calc(minnl,secl-1,secr+1,maxxr);
            }else{
                if(p[1].r >= secl-1 || p[2].l <= secr+1){
                    p1 += calc(minnl,secl-1,secr+1,maxxr);
                }else{
                    p1 += calc(minnl,secl-1,p[2].l,maxxr)+calc(minnl,p[1].r,secr+1,maxxr)-calc(minnl,p[1].r,p[2].l,maxxr);
                }
            }
            cout<<p1<<endl;
        }
    }
    return 0;
}
```
