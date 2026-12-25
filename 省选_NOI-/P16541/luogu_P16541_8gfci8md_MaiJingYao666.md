## $\texttt{Solution of P16541 [EGOI 2026] 饼干 / Biscuits}$

首先从栈底开始考虑，考虑 $dp_i$ 表示保留 $[i,n]$ 的 Bianca 最大幸福值，转移从 $dp_j+w_{j+1}$（$n+1\ge j>i$）中来；Aurora 希望自己最大即 Bianca 最小，所以一定会 ban 掉最大的，因此每次转移是次小值。

想起我们维护次小值的操作，则我们实际上只用维护两元组 $(a,b)$，然后一开始一个挂在 $a_n$，一个挂在 $a_{n-1}$，然后每次你枚举到 $x$ 了就选择较小的一个加上 $a_x$。

考虑多次询问带修怎么做，我们发现 $V\le 50$ 很小是一直没有被用上的，我们也发现进入到一个 $x$ 时及往后的 $(a,b)$ 的总增量只和当前时刻的 $a-b$ 时相关的，方便起见取绝对值，然后这个由于每次是加小的，是 $\le V$ 的。

然后对于一次修改考虑往前往后的影响，注意到这种形式是支持相邻区间合并的，因此用一个线段树维护就可以了。

时间复杂度 $O(nV\log{n})$。

### AC code

实现时方便起见可以先翻转掉 $a$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+50;
int n,q;
int w[N];
int t[N<<2][2][51];
void modify(int p,int l,int r,int x,int w){
    if(l==r){
        for(int i=0;i<=50;i++){
            t[p][0][i]=w;
            t[p][1][i]=0;
        }
        return;
    }
    int mid=l+r>>1;
    if(x<=mid) modify(p<<1,l,mid,x,w);
    else modify(p<<1|1,mid+1,r,x,w);
    for(int i=0;i<=50;i++){
        int x=0,y=i;
        x+=t[p<<1][0][i];
        y+=t[p<<1][1][i];
        int ii=abs(x-y);
        if(x>y){
            x+=t[p<<1|1][1][ii];
            y+=t[p<<1|1][0][ii];
        }
        else{
            x+=t[p<<1|1][0][ii];
            y+=t[p<<1|1][1][ii];
        }
        t[p][0][i]=x;
        t[p][1][i]=y-i;
    }
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>q;
    for(int i=n;i>=1;i--){
        int x;
        cin>>x;
        modify(1,1,n,i,x);
    }
    cout<<min(t[1][0][0],t[1][1][0])<<'\n';
    while(q--){
        int p,z;
        cin>>p>>z;
        p=n-p;
        modify(1,1,n,p,z);
        cout<<min(t[1][0][0],t[1][1][0])<<'\n';
    }
}
```
