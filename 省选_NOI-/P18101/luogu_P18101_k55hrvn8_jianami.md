本文用 $L,R$ 表示询问区间，$l,r$ 表示操作区间。

首先考虑哪些颜色会被覆盖。

1. 一个操作 $[1,l_1]$ 在 $[1,l_2]$ 前面，且 $l_1<l_2$，那 $[1,l_1]$ 就废了。这点明了最后能被计入答案的 $l$，一定都是询问区间所有 $l$ 的后缀最大值。$r$ 同理。

2. 如果有两个区间 $[1,l],[r,n]$ 满足 $l + 1\ge r$（也就是它们可以覆盖全局），那么在它们前面的所有操作都废了。

离线存储所有查询 $[L,R]$，存储前先在区间中二分查找满足情况 2 的位置（具体而言，对于一个位置 $i$，判断是否有 $[i,R]$ 所有操作中 $\max_l + 1 \ge \min_r$，用 ST 实现）。如果找到位置 $p$，令 $L=p$。

然后按 $R$ 扫描线，使用两个存放下标的单调栈，分别维护 $[1,l]$ 的后缀最大值和 $[r,n]$ 的后缀最小值，每次把新加入的 $R$ 位置的操作区间入对应的栈。处理查询 $[L,R]$ 时，在两个栈中分别二分大于等于 $L$ 的元素个数即可。

实现时注意需要特殊处理 $[1,n]$ 的区间。具体见代码。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 5e5 + 10;

int a[N],b[N],o[N],n,m,k;
int mx[21][N],mn[21][N];

int read(){
    char c = getchar_unlocked();
    int f = 1,p = 0;
    while(!isdigit(c)){
        if(c == '-') f = -1;
        c = getchar_unlocked();
    }
    while(isdigit(c)) p = p * 10 + c - '0',c = getchar_unlocked();
    return f<0?-p:p;
}

void init(){
    for(int i = 1;i <= m;i ++) mx[0][i] = a[i],mn[0][i] = b[i];
    for(int j = 1;j <= 19;j ++){
        for(int i = 1;i + (1 << j) - 1 <= m;i ++){
            mx[j][i] = max(mx[j - 1][i],mx[j - 1][i + (1 << (j - 1))]);
            mn[j][i] = min(mn[j - 1][i],mn[j - 1][i + (1 << (j - 1))]);
        }
    }
}

int query1(int l,int r){
    int k = log2(r - l + 1);
    return max(mx[k][l],mx[k][r - (1 << k) + 1]);
}

int query2(int l,int r){
    int k = log2(r - l + 1);
    return min(mn[k][l],mn[k][r - (1 << k) + 1]);
}

int s1[N],s2[N],ans[N];

struct ask{
    int l,r,ord,ans;
}q[N];

signed main(){

    n = read();m = read();k = read();
    for(int i = 1;i <= m;i ++){
        int x;o[i] = read();x = read();
        if(o[i] == 0 && x != n) a[i] = x,b[i] = n + 1;
        else if(o[i] == 1 && x != 1) a[i] = 0,b[i] = x;
        else a[i] = n,b[i] = 1;
    }
    
    init();

    for(int i = 1;i <= k;i ++){
        q[i].l = read();q[i].r = read();q[i].ord = i;
        int l = 1,r = q[i].r,res = 0;
        while(l <= r){
            int mid = (l + r) >> 1;
            if(query1(mid,q[i].r) + 1 >= query2(mid,q[i].r)) res = mid,l = mid + 1;
            else r = mid - 1;
        }
        if(res >= q[i].l) q[i].l = res;
    }
    sort(q + 1,q + k + 1,[](ask n1,ask n2){
        return n1.r < n2.r;
    });

    int tp1 = 0,tp2 = 0,pos = 0;
    for(int i = 1;i <= m;i ++){
        if(a[i]){
            while(tp1 && a[s1[tp1]] <= a[i]) tp1 --;
            s1[++tp1] = i;
        }
        if(b[i] != n + 1){
            while(tp2 && b[s2[tp2]] >= b[i]) tp2 --;
            s2[++tp2] = i;
        }
         while(pos < k && q[pos + 1].r == i){
            pos ++;
            int p1 = lower_bound(s1 + 1,s1 + tp1 + 1,q[pos].l) - s1;
            int p2 = lower_bound(s2 + 1,s2 + tp2 + 1,q[pos].l) - s2;
            if(a[q[pos].l] == n) ans[q[pos].ord] = tp1 + tp2 - p1 - p2 + 1;
            else ans[q[pos].ord] = tp1 + tp2 - p1 - p2 + 2;
        }
    }

    for(int i = 1;i <= k;i ++){
        cout << ans[i] << '\n';
    }
    

    return 0;
}
```
