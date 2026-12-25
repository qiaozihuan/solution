# 分析：
先枚举单个 $AB$ 的总长度，由于时间要求，编写一个函数求出 $AB$ 的个数 $k$，注意时间要求不超过 $O(1)$ 可以预处理出串的前缀的奇偶个数和后缀的奇偶个数。然后再确定的奇偶性情况，其实只有 $ABC=C$ 和 $C=C$ 两种情况，所以要分类讨论。最后确定 $A$ 的奇偶性，可以用树状数组来找，先把前缀的奇数个数放进树状数组里面，然后铜锅 $C$ 的奇数个数来找出有几种情况。记得分类一下，当 $ABC=C$ 时，有 $\frac{k}{2}$ 种奇数个数的情况；当 $C=C$ 时，有 $\frac{k+1}{2}$ 种奇数个数的情况，乘上 $A$ 的情况数就能过了。

```cpp
#include<bits/stdc++.h>
#define lowbit(x) ((x)&(-x))
using namespace std;
const int yuantc=1145141,INF=1e20;
int a,n,tree[35];
void upd(int x){while(x<=30){tree[x]++;x+=lowbit(x);}}
int ask(int x){int res=0;while(x){res+=tree[x];x-=lowbit(x);}return res;}
char t[yuantc];
int z[yuantc];
void yuan()
{
  z[1]=n;
  for(int i=2,l=0,r=0;i<=n;i++)
  {
    if(i<=r) z[i]=min(z[i-l+1],r-i+1);
    while(i+z[i]<=n&&t[i+z[i]]==t[z[i]+1]) ++z[i];
    if(i+z[i]-1>r) l=i,r=i+z[i]-1;
  }
}
int pree[yuantc],pos[yuantc],cnt[26];
void tc()
{
  for(int i=0;i<26;i++) cnt[i]=0;
  for(int i=1;i<=n;i++)
  {
    ++cnt[t[i]-'a'];
    if(cnt[t[i]-'a']&1) pree[i]=pree[i-1]+1;
    else pree[i]=pree[i-1]-1;
  }
  for(int i=0;i<26;i++) cnt[i]=0;
  for(int i=n;i>=1;i--)
  {
    ++cnt[t[i]-'a'];
    if(cnt[t[i]-'a']&1) pos[i]=pos[i+1]+1;
    else pos[i]=pos[i+1]-1;
  }
}
int main()
{
  cin>>a;
  while(a--)
  {
    cin>>t+1;
    n=strlen(t+1);
    memset(tree,0,sizeof(tree));
    memset(z,0,sizeof(z));
    memset(pos,0,sizeof(pos));
    memset(pree,0,sizeof(pree));
    yuan();
    tc();
    long long res=0;
    for(int i=2;i<n;i++)
    {
      int k=min(z[i+1]+i,n-1)/i;
      upd(pree[i-1]+1);
      res+=1ll*ask(pos[k*i+1]+1)*((k+1)/2);
      res+=1ll*ask(pos[k*i+1-i]+1)*(k/2);
    }
    printf("%lld\n",res);
  }
  return 0;
}
```
