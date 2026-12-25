给出一些颜色的砖块的数量。要求首位必须为 $p$ 颜色，末位必须为 $q$ 颜色。请给出一种方案使得能放完所有方块，且相邻两个方块颜色不同。

考虑贪心。每次先尽量选剩余数量最大的颜色，如果与前一位相同，则选次大的颜色。而我们可以发现若最大的和次大的都选不了的话（也就是当前位和最后一个方块选的颜色刚好是当前的最大和次大），则不存在一种合法的方案。感性理解：因为假设你选了第三大的，后面最大和次大还得填，第三大肯定先填完因为最大和次大都要匹配。

对于 $n=1$ 的情形特判一下：当且仅当 首尾颜色一样且给出数量为 $1$ 时，是合法的。

时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e7;
int n,bg,ed;
struct node{
  int c,x;
  bool operator<(const node&a)const{
    if(x!=a.x) return x<a.x;
    return c!=ed;
  }
};
int res[N];
priority_queue<node> q;
int main(){
  cin.tie(0)->sync_with_stdio(0);
  cin>>n>>bg>>ed;
  if(n==1) {
    cin>>n;
    int res=n==1&&bg==1&&ed==1;
    cout<<res;
    return 0;
  }
  int S=0;
  for(int i=1;i<=n;++i){
    int x; cin>>x;
    S+=x;
    if(i==bg) --x;
    if(i==ed) --x;
    q.push({i,x});
  }
  res[1]=bg,res[S]=ed;
  int p=1;
  for(node x,y;q.size()&&q.top().x;++p){
    x=q.top(),q.pop();
    if(q.size()){
      y=q.top(),q.pop();
      if(x.c==res[p]&&y.c==res[p+2]) return (cout<<0),0;
      if(y.c==res[p]&&x.c==res[p+2]) return (cout<<0),0;
      if(res[p]==x.c) q.push({x.c,x.x}),q.push({y.c,y.x-1}),res[p+1]=y.c;
      else q.push({y.c,y.x}),q.push({x.c,x.x-1}),res[p+1]=x.c;
    }
    else {
      if(x.c==res[p]) return (cout<<0),0;
      q.push({x.c,x.x-1});
      res[p+1]=x.c;
    }
  }
  for(int i=1;i<=S;++i){
    cout<<res[i];
    if(i!=S) cout<<' ';
  }
  return 0;
}

```
