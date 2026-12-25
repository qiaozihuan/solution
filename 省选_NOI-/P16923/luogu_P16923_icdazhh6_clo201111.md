第一篇“在该题为青题时就写的青题题解”喵。

### 思路
做过 [P2709](https://www.luogu.com.cn/problem/P2709) 的都知道，看到静态离线而且有关区间的题，很难不想到莫队。

不过这需要对数学期望进行转化。

定义 $p(x)$，若 $x$ 为真则 $p(x)=1$ 否则 $p(x)=0$。对于一个长度为 $len$ 的排列 $a$，根据题意中的定义，它的色段数 $cnt$ 为 $1+\sum p(a_i\neq a_{i+1})$。

于是色段数的期望 $E[cnt]$ 就是 $len-1$ 乘上相邻两个位置颜色不同的概率再加一。

设 $t_i$ 为颜色 $i$ 出现的次数，则相邻两个位置颜色相同的概率为 $\sum \dfrac{t_i}{len}\times \dfrac{t_i-1}{len-1}=\sum \dfrac{t_i(t_i-1)}{len(len-1)}$。

因此相邻两个位置颜色不同的概率为 $1-\sum \dfrac{t_i(t_i-1)}{len(len-1)}$。

所以 $E[cnt]=1+(len-1) \left[1-\sum \dfrac{t_i(t_i-1)}{len(len-1)}\right]=len+1-\sum \dfrac{t_i^2}{len}$。

对于区间 $[l,r]$，答案就是 $r-l+2-\sum \dfrac{t_i^2}{r-l+1}$，除以 $r-l+1$ 就是乘其逆元，用快速幂解决，剩下只需要用莫队维护 $\sum t_i^2$。于是这就和 [P2709](https://www.luogu.com.cn/problem/P2709) 一模一样了。

时间复杂度 $O((n+q)\sqrt n)$。

### 代码
```cpp
#include<iostream>
#include<stdlib.h>
#include<algorithm>
#include<string.h>
#include<numeric>
#include<math.h>
#include<vector>
#include<set>
#include<queue>
using namespace std;
const int Mod=998244353;
struct node {
  int l,r,id;
};
int T,n,m,blockSize,l,r,res;
int a[100005],cnt[100005],ans[100005];
node q[100005];
int quickPower(int a,int b) {
  if(b==0)
    return 1;
  int t=quickPower(a,b>>1);
  t=(1ll*t*t)%Mod;
  if(b%2)
    t=(1ll*t*a)%Mod;
  return t;
}
void add(int x) {
  res=(res+(cnt[a[x]]<<1)+1)%Mod;
  cnt[a[x]]++;
}
void del(int x) {
  --cnt[a[x]];
  res=(res-(cnt[a[x]]<<1)-1+Mod)%Mod;
}
int main() {
  ios::sync_with_stdio(0);
  cout.tie(0);
  cin>>T;
  while(T--) {
    cin>>n>>m;
    blockSize=max((int)(n/sqrt(m)),1);
    for(int i=1;i<=n;i++) {
      cin>>a[i];
      cnt[a[i]]=0;
    }
    for(int i=1;i<=m;i++) {
      cin>>q[i].l>>q[i].r;
      q[i].id=i;
	}
	sort(q+1,q+m+1,[&](const node n,const node m) {
	  if(n.l/blockSize!=m.l/blockSize)
	    return n.l<m.l;
	  else
	  if((n.l/blockSize)%2)
	    return n.r<m.r;
	  else
	    return n.r>m.r;
	});
	l=1,r=res=0;
	for(int i=1;i<=m;i++) {
	  while(l>q[i].l) {
	    add(--l);
	  }
	  while(r<q[i].r) {
	    add(++r);
	  }
	  while(r>q[i].r) {
	    del(r--);
	  }
	  while(l<q[i].l) {
	    del(l++);
	  }
	  ans[q[i].id]=(((r-l+2-1ll*res*quickPower(r-l+1,Mod-2))%Mod)+Mod)%Mod;
	}
	for(int i=1;i<=m;i++)
	  cout<<ans[i]<<'\n';
  }
}

```
