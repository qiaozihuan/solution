先贪心，我们发现学生的分组方式必然是每个班排序后相邻两个分为一组最优，同时课桌一定是从小往大放更优（这里的大小关系只左端点更小且右端点更小），可以用调整法证明正确性。统计答案的话先归成 $n$ 类每类 $2m$ 个人和 $1$ 张桌子配对，如果枚举配对那张桌子双指针统计答案，时间复杂度 $O(n(m+k))$ 无法通过。

发现上述做法没有用到课桌的单调性。我们可以用分治决策单调性来得到哪张桌子最优。时间复杂度 $O(nm+k)\log(nm)$。

Code:

```c++
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=(j);i<=(k);++i)
#define ForDown(i,j,k) for(int i=(j);i>=(k);--i)
#define within :
#define LJY main
using namespace std;
typedef long long ll;
const int N=2e5+5;
const ll inf=4e18;
mt19937 rnd(chrono::system_clock::now().time_since_epoch().count());
inline int read(){
  char ch=getchar();int x=0,f=1;
  while(ch<'0'||ch>'9'){if(ch=='-') f=-1;ch=getchar();}
  while(ch>='0'&&ch<='9')
    x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
  return x*f;
}
int m,n,k;ll ans;
pair<int,int>a[N];
vector<int>v[N];
void solve(int L,int R,int l,int r){ // 分治决策单调性
  if(L>R||l>r) return;
  int mid=(L+R)>>1,Mx=0,j=0,k=0;
  ll Mn=inf,pos=l,pre=0,suf=0;
  for(int x within v[mid]) suf+=x;
  For(i,l,r){
    if(a[i].second<=Mx) continue;Mx=a[i].second;
    while(j<2*m&&v[mid][j]<a[i].first) pre+=v[mid][j],j++;
    while(k<2*m&&v[mid][k]<a[i].second) suf-=v[mid][k],k++;
    // 双指针计算答案
    ll res=(ll)j*a[i].first-pre+suf-(ll)(2*m-k)*a[i].second;
    if(res<Mn) Mn=res,pos=i;
  }ans+=Mn;
  solve(L,mid-1,l,pos);solve(mid+1,R,pos,r);
}
signed LJY(){
  m=read();n=read();k=read();
  For(i,1,k) a[i].first=read(),a[i].second=read();
  sort(a+1,a+1+k);
  For(i,1,m){
    static vector<int>tmp(2*n);
    For(j,0,2*n-1) tmp[j]=read();
    sort(tmp.begin(),tmp.end());
    For(j,0,2*n-1) v[(j>>1)+1].emplace_back(tmp[j]); // 排序分类
  }For(i,1,n) sort(v[i].begin(),v[i].end());
  solve(1,n,1,k);printf("%lld",ans);
  return 0;
}
```
