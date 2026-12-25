决策单调性？我不造啊。

我们考虑换换等式：$h_j+\sqrt{i-j}-h_i\le p$。其中 $h_i$ 已经确定。

如果没有中间那个绝对值，这件事情是好办的，直接使用 ST 表解决最大值问题即可。但是我们发现 $|i-j|$ 最多变 $\sqrt{n}$ 次，于是对于每一次分段处理即可。

需要注意的是题目中的 $\le$ 在 $\sqrt{|i+j|}$ 不为整数时会退化成 $<$。于是对于是整数的那个数单独处理即可。

只要你提前处理出 $[1,n]$ 的 $\log$，那么时间复杂度是预处理 $O(n\log n)$，处理答案 $O(n\sqrt{n})$。可以通过此题。

```cpp
/*
slow is fast
*/
#include <bits/stdc++.h>
#define ll long long
#define pre(i,a,b) for(int i=a;i<=b;++i)
#define suf(i,a,b) for(int i=a;i>=b;--i)
using namespace std;
const int N=1e5+5;
int n,w,len;
array<int,N> h,L,R,ans,lg;
array<array<int,19>,N> f;
void cmx(int &a,int b) { if(a<b) a=b; }
[[nodiscard]] \
int mx(int l,int r) { return max(f[l][lg[r-l+1]],f[r-(1<<lg[r-l+1])+1][lg[r-l+1]]); }
void ex(int l,int r,int c,int val,int i) {
  if(r<1||l>n) return ;
  if(c==0) assert(r<=n),ans[i]=max(ans[i],h[r]+val-h[i]),--r;
  else assert(l>=1),ans[i]=max(ans[i],h[l]+val-h[i]),++l;
  if(r<1||l>n) return ;
  l=max(1,l),r=min(n,r);
  int hj=mx(l,r);
  ans[i]=max(ans[i],hj+val-h[i]+1);
}
void solve() {
  cin>>n,len=log2(n),w=sqrt(n);
  pre(i,1,n) cin>>h[i],f[i][0]=h[i];
  lg[0]=-1;
  pre(i,1,n) lg[i]=lg[i>>1]+1;
  pre(i,1,n) ans[i]=0;
  pre(i,1,len) pre(j,1,n-(1<<(i-1))) f[j][i]=max(f[j][i-1],f[j+(1<<(i-1))][i-1]);
  pre(i,1,n) {
    int x=sqrt(i);
    R[x]=i,(L[x]==0)&&(L[x]=i);
  }
  pre(i,1,n) pre(j,1,w) ex(i-R[j],i-L[j],0,j,i),ex(i+L[j],i+R[j],1,j,i);
  pre(i,1,n) cout<<ans[i]<<endl;
}
int main(){
  freopen("text.in","r",stdin);
  freopen("text.out","w",stdout);
  ios::sync_with_stdio(false);
  cin.tie(0);cout.tie(0);
  int T=1;
  while(T--) solve();
  return 0;
}
```

我们根号玩家真是太有实力了！
