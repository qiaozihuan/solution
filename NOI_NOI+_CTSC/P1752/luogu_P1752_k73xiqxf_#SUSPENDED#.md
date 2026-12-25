## 题目传送门：[P1752 点菜](https://www.luogu.com.cn/problem/P1752)
## 思路：
我们先来看算法标签，如下图：[算法标签](https://cdn.luogu.com.cn/upload/image_hosting/hdteascq.png?x-oss-process=image/resize,m_lfit,h_170,w_225)。

我们可以知道本题的算法，可是怎么把[这三者](https://cdn.luogu.com.cn/upload/image_hosting/hdteascq.png?x-oss-process=image/resize,m_lfit,h_170,w_225)结合在一起呢？

不难发现，贪心算法可以套到二分答案的 check 函数里，再与堆一结合，完美！！！
## AC Code:
```cpp
#include<bits/stdc++.h>
#include<iostream>
#include<cmath>
#include<cstdio>
#include<map>
#include<ios>
#include<ostream>
#include<queue>
#include<stack>
#include<vector>
#include<set>
#include<string>
#include<cwchar>
#include<fstream>
#include<list>
#include<iomanip>
#include<cwctype>
#include<utility>
#include<iosfwd>
#include<streambuf>
#include<algorithm>
#include<bitset>
#include<complex.h>
#include<ctime>
#define ll long long
using namespace std;
const int maxn=50005,maxm=2e5+5;ll P[maxn],Q[maxn];int q,n,m,p,ans=-1;pair<ll,ll>M[maxm];
bool check(int week)
{
 int j=1,tot=0;priority_queue<int> pq;
 for (int i=1;i<=m;i++)
 {
  for (;j<=p&&P[j]>M[i].first;j++)
  {
   for (int k=1;k <= week;k++)
   {
    if(pq.empty())break;else pq.pop();
   }
    pq.push(M[i].second);
  }
 }
 for(;j <= p;j++){
  for (int k=1;k<=week;k++)
  {
   if (pq.empty())break;else pq.pop();
  }
 }
 for (int i=1;i <= q;i++)
 {
  while (!pq.empty() && Q[i] < pq.top())
  {
  	pq.pop();tot++;
  }
  for (int k=1;k<=week;k++)
   if(pq.empty())break;
   else pq.pop();
 }
 return (n-p-q)*week>=tot+pq.size();
}
int main()
{
 cin>>n>>m>>p>>q;
 for(int i=1;i<=m;i++)
  cin>>M[i].first>>M[i].second;
 for (int i=1;i <= p;i++)cin>>P[i];
 for (int i=1;i <= q;i++)cin>>Q[i];
 sort(M+1,M+m+1);reverse(M+1,M+m+1);sort(P+1,P+p+1);reverse(P+1,P+p+1);sort(Q+1,Q+q+1);reverse(Q+1,Q+q+1);
 int l=1,r=m,mid;
 while(l<=r)
 {
  mid=(l+r)/2;if(check(mid))ans=mid,r=mid-1;else l=mid+1;
 }
 cout<<ans;
}
``````
