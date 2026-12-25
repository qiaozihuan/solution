### 题解：P17689 [IO 2025 #2] 巨型字母

给个题解区没有的做法。

### 思路
先枚举掉 $r$，然后考虑对于每个 $l$ 用一个线段树维护 $\left[ l,r \right]$ 的贡献。

接着考虑先维护区间 $\gcd$，维护方式和 [P9989](https://www.luogu.com.cn/problem/P9989) 类似，就是维护区间的 $\operatorname{lcm}$，然后区间修改是判断修改的数是否整除区间 $\operatorname{lcm}$，整除的话显然没有意义，这样每个数最多只会被有效操作 $\log_{2}{V}$ 次，这里单次操作是 $O(\log_{2}{n} \log_{2}{V})$ 的。

然后考虑后面的区间 $\max$，但你发现其实不是特别好用懒标记去直接维护，所以考虑先跑一个单调栈维护出 $a_i$ 左边第一个大于 $a_i$ 的位置，记为 $L_i$，那么区间 $\max$ 就变成了区间覆盖，只需要额外维护一下另一边区间 $\gcd$ 的总和就可以 $O(1)$ 懒标记下传了，这里单次操作是 $O(\log_{2}{n})$。

时间复杂度在于区间 $gcd$ 的更新，为 $O(n \log_{2}{n} \log_{2}{V})$，空间复杂度 $O(n)$。
### AC Code

```cpp
#include<bits/stdc++.h>
#define gcd __gcd
#define int long long 
#define i128 __int128
#define ls (p*2)
#define rs (p*2+1)
#define mid ((l+r)/2)

using namespace std;

const int N=2e5+5,inf=1e18,mod=1e9+7;
int n,L[N],a[N],ans;
int lcm(int a,int b){
  if(!a||!b) return 0;
  i128 g=(i128)a/gcd(a,b)*(i128)b;
  if(g>inf) g=inf;
  return g;
}
struct node{
  int lcm,sum,x,y,tag,sumx;//x是叶子的gcd，sumx是区间的x总和，sum就是区间x*y总和
}tr[N*4];
void p_u(int p){
  tr[p].sum=(tr[ls].sum+tr[rs].sum)%mod;
  tr[p].lcm=lcm(tr[ls].lcm,tr[rs].lcm);
  tr[p].sumx=(tr[ls].sumx+tr[rs].sumx)%mod;
}
void down(int p,int v){//在点p传下为v的懒标记
  tr[p].y=v;tr[p].tag=v;
  tr[p].sum=tr[p].sumx*v%mod;
}
void p_d(int p){
  int &t=tr[p].tag;
  if(t){
    down(ls,t);
    down(rs,t);
    t=0;
  }
}
void upd(int p,int l,int r,int lx,int rx,int v){
  if(tr[p].lcm&&v%tr[p].lcm==0) return ;//对这个区间做gcd没有意义直接跳过
  if(l==r){
    tr[p].lcm=gcd(tr[p].lcm,v);
    tr[p].x=tr[p].lcm;
    tr[p].sumx=tr[p].x;
    tr[p].sum=tr[p].x*tr[p].y%mod;
    return ;
  }
  p_d(p);
  if(lx<=mid) upd(ls,l,mid,lx,rx,v);
  if(rx>mid) upd(rs,mid+1,r,lx,rx,v);
  p_u(p);
}
void mfy(int p,int l,int r,int lx,int rx,int v){
  if(lx<=l&&r<=rx){
    down(p,v);
    return ;
  }
  p_d(p);
  if(lx<=mid) mfy(ls,l,mid,lx,rx,v);
  if(rx>mid) mfy(rs,mid+1,r,lx,rx,v);
  p_u(p);
}
int32_t main(){
  ios::sync_with_stdio(0);
  cin.tie(0);cout.tie(0);
  cin>>n;
  for(int i=1;i<=n;i++) cin>>a[i];
  stack<int> st;
  for(int i=1;i<=n;i++){
    while(!st.empty()&&a[st.top()]<=a[i]) st.pop();
    if(st.empty()) L[i]=0;
    else L[i]=st.top();
    st.push(i);
  }
  for(int i=1;i<=n;i++){
    upd(1,1,n,1,i,a[i]);
    mfy(1,1,n,L[i]+1,i,a[i]);
    ans+=tr[1].sum;ans%=mod;
  }
  cout<<ans;
}

```
