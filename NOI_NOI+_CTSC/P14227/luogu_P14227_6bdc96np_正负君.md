交互。

## 题意

交互库里有一个长度为 $n$ 的**排列** $a$。每次可以询问一个长度为 $n$ 的序列，会收到一个答案 $x$，表示询问的序列中，有几个位置和隐藏的排列相同。

请在 $6666$ 次询问内找出这个排列。其中 $n\le 10^3$。

## 思路

### $n\log n$

我们可以询问 $(x,x,\dots,x)$，然后二分来确定一个数的位置，这样的操作次数是 $n\log n$ 的。

### $\frac 2 3 n\log n$

考虑将 $[1,mid]$ 填 $x$，$[mid+1,n]$ 填 $y$，询问 $(x,x,\dots,y,y,\dots)$，如果返回 $0$ 或 $2$，一定可以确定两个数在哪个区间内；如果是 $1$，则只能判断是在同一侧，但是只要我们找到下一个和它们其中一个异侧的就可以确定所有还没有确定的。

来分析一下次数。各有 $\frac 1 2$ 的概率两个数分布在同侧或异侧，若为异侧则直接确定 $2$ 个数；否则，在找到下一个异侧的可以确定所有的同侧，平均可以确定 $1$ 个数，所以确定一个数期望为 $\frac 2 3$ 次，而需要 $\log n$ 次迭代来确定 $n$ 个数，所以期望为 $\frac 2 3 n\log n \approx 6644$。加个随机化。

::::success[代码]

```cpp line-numbers
#include<iostream>
#include<algorithm>
#include<vector>
#include<random>
#include<chrono>
using namespace std;
const int N=1e3+10;
int n,ans[N];
int query(int l,int r,int x,int y)
{
  int mid=l+(r-l)/2,res;
  cout<<"0 ";
  for(int i=1; i<=mid; ++i)cout<<x<<' ';
  for(int i=mid+1; i<=n; ++i)cout<<y<<' ';
  cout<<endl;
  cin>>res;
  return res;
}
void solve(int l,int r,vector<int>x)
{
  int id=0,mid=l+(r-l)/2;
  vector<int>L,R;
  unsigned seed=chrono::system_clock::now().time_since_epoch().count();
  shuffle(x.begin(),x.end(),default_random_engine(seed));
  if(l==r)
  {
    ans[l]=x[0];
    return;
  }
  for(int i=0; i+1<x.size(); ++i)
  {
    int q=query(l,r,x[i],x[i+1]);
    if(q==0)
    {
      while(id<=i)R.push_back(x[id++]);
      L.push_back(x[i+1]);
      ++i;
      id=i+1;
    }
    else if(q==2)
    {
      while(id<=i)L.push_back(x[id++]);
      R.push_back(x[i+1]);
      ++i;
      id=i+1;
    }
  }
  int flag=L.size()!=mid-l+1;
  if(id<x.size())while(id<x.size())
      if(flag)L.push_back(x[id++]);
      else R.push_back(x[id++]);
  solve(l,mid,L);
  solve(mid+1,r,R);
  return;
}
signed main()
{
  cin>>n;
  vector<int>x;
  for(int i=1; i<=n; ++i)x.push_back(i);
  solve(1,n,x);
  cout<<"1 ";
  for(int i=1; i<=n; ++i)cout<<ans[i]<<" \n"[i==n];
  return 0;
}
```

::::
