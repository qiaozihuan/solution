构造。

## 题意

给定两个只包含 $\texttt{a}$ 和 $\texttt{b}$ 的字符串，每次操作可以把两个字符串的任意前缀进行交换（前缀长度可以为 $0$），问最少多少次操作可以使的一个串只有 $\texttt{a}$，另一个串只有 $\texttt{b}$。

## 思路

显然多个相同的字符可以压缩成一个，两个相同的字符可以消除一个，所以最终字符串形如 $\texttt{ababa}$。

如果首位相同，一个串交换奇数位置，另一个交换偶数位置，这样可以消除两个字符；如果不同则选择奇数位置交换，也可以消除两个。尽量保持两串长度相等，注意长度为 $1$ 的特判。代码难写。

::::success[代码]

```cpp line-numbers
#include<iostream>
#include<vector>
#include<deque>
using namespace std;
int eval_cost(int n,int m,int colA,int colB)
{
  if(n==1&&m==1)return(colA==colB?1:0);
  if(colA!=colB)return max(n,m)-1;
  else return(n==m?n:max(n,m)-1);
}
struct State
{
  int n,m,colA,colB;
};
State get_next_state(int n,int m,int colA,int colB,int x,int y)
{
  int n_prime,m_prime;
  int colA_prime,colB_prime;
  if(y==0)
  {
    n_prime=n-x;
    colA_prime=colA^(x%2);
  }
  else if(n-x==0)
  {
    n_prime=y;
    colA_prime=colB;
  }
  else
  {
    int end_B=colB^((y-1)%2);
    int start_A=colA^(x%2);
    n_prime=(end_B==start_A?y+(n-x)-1:y+(n-x));
    colA_prime=colB;
  }
  if(x==0)
  {
    m_prime=m-y;
    colB_prime=colB^(y%2);
  }
  else if(m-y==0)
  {
    m_prime=x;
    colB_prime=colA;
  }
  else
  {
    int end_A=colA^((x-1)%2);
    int start_B=colB^(y%2);
    m_prime=(end_A==start_B?x+(m-y)-1:x+(m-y));
    colB_prime=colA;
  }
  return {n_prime,m_prime,colA_prime,colB_prime};
}
pair<int,int> apply_step(deque<int>&A,char&colA,deque<int>&B,char&colB,int x,int y)
{
  int lenA=0;
  deque<int> prefA;
  for(int i=0; i<x; ++i)
  {
    lenA+=A.front();
    prefA.push_back(A.front());
    A.pop_front();
  }
  int lenB=0;
  deque<int>prefB;
  for(int i=0; i<y; ++i)
  {
    lenB+=B.front();
    prefB.push_back(B.front());
    B.pop_front();
  }
  char new_colA=colA;
  if(!prefB.empty())
  {
    new_colA=colB;
    char end_col=(colB=='a'?(y%2==1?'a':'b'):(y%2==1?'b':'a'));
    char start_rem=(colA=='a'?(x%2==1?'b':'a'):(x%2==1?'a':'b'));
    if(!A.empty()&&end_col==start_rem)
    {
      int merged=prefB.back()+A.front();
      prefB.pop_back();
      A.pop_front();
      A.push_front(merged);
    }
    for(int i=(int)prefB.size()-1; i>=0; --i)A.push_front(prefB[i]);
  }
  else new_colA=(colA=='a'?(x%2==1?'b':'a'):(x%2==1?'a':'b'));
  char new_colB=colB;
  if(!prefA.empty())
  {
    new_colB=colA;
    char end_col=(colA=='a'?(x%2==1?'a':'b'):(x%2==1?'b':'a'));
    char start_rem=(colB=='a'?(y%2==1?'b':'a'):(y%2==1?'a':'b'));
    if(!B.empty()&&end_col==start_rem)
    {
      int merged=prefA.back()+B.front();
      prefA.pop_back();
      B.pop_front();
      B.push_front(merged);
    }
    for(int i=(int)prefA.size()-1; i>=0; --i)B.push_front(prefA[i]);
  }
  else new_colB=(colB=='a'?(y%2==1?'b':'a'):(y%2==1?'a':'b'));
  colA=new_colA;
  colB=new_colB;
  return {lenA,lenB};
}
int main()
{
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  string s,t;
  if(!(cin>>s>>t))return 0;
  deque<int>A,B;
  char colA=s[0],colB=t[0];
  int cur=0;
  for(size_t i=0; i<s.size(); ++i)
  {
    if(i>0&&s[i]!=s[i-1])
    {
      A.push_back(cur);
      cur=0;
    }
    cur++;
  }
  A.push_back(cur);
  cur=0;
  for(size_t i=0; i<t.size(); ++i)
  {
    if(i>0&&t[i]!=t[i-1])
    {
      B.push_back(cur);
      cur=0;
    }
    ++cur;
  }
  B.push_back(cur);
  vector<pair<int,int>>ans;
  int n=A.size(),m=B.size();
  int cA=(colA=='b'),cB=(colB=='b');
  if(eval_cost(n,m,cA,cB)==0)
  {
    cout<<"0\n";
    exit(0);
  }
  int best_cost=1e9,best_x=0,best_y=0;
  int max_x=(n>=m?n:min(n,2));
  int max_y=(m>n?m:min(m,2));
  for(int x=0; x<=max_x; ++x)for(int y=0; y<=max_y; ++y)
    {
      if((x==0&&y==0)||(x==n&&y==m))continue;
      State nxt=get_next_state(n,m,cA,cB,x,y);
      int cost=1+eval_cost(nxt.n,nxt.m,nxt.colA,nxt.colB);
      if(cost<best_cost)
      {
        best_cost=cost;
        best_x=x;
        best_y=y;
      }
    }
  ans.push_back(apply_step(A,colA,B,colB,best_x,best_y));
  while(true)
  {
    n=A.size();
    m=B.size();
    cA=(colA=='b');
    cB=(colB=='b');
    if(eval_cost(n,m,cA,cB)==0)break;
    int cur_eval=eval_cost(n,m,cA,cB);
    int opt_x=0,opt_y=0;
    for(int x=0; x<=min(n,2); ++x)
    {
      for(int y=0; y<=min(m,2); ++y)
      {
        if((x==0&&y==0)||(x==n&&y==m))continue;
        State nxt=get_next_state(n,m,cA,cB,x,y);
        if(eval_cost(nxt.n,nxt.m,nxt.colA,nxt.colB)==cur_eval-1)
        {
          opt_x=x;
          opt_y=y;
          break;
        }
      }
      if(opt_x||opt_y)break;
    }
    ans.push_back(apply_step(A,colA,B,colB,opt_x,opt_y));
  }
  cout<<ans.size()<<'\n';
  for(auto x:ans)cout<<x.first<<' '<<x.second<<'\n';
  return 0;
}
```

::::
