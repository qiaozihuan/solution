# preface
没有想出最后一步，感觉很神啊。

# solution
考虑直接贪心，用 multiset 维护当前的右括号和左括号的选择。

对于往左侧加两个数的操作，相当于将原来的左端点取消强制为左括号的限制，将其与 $x$ 先加入左端点集合，然后再弹出集合内最小的，这肯定是合法的，而且我们发现这也达到了理论上界。

对于往右侧加两个数的操作是类似的，先改为右括号再从中弹出最大的变为左括号。

考虑左右各加一个数，我们考虑去维护去首去尾的，遇到一个这种操作就相当于给去首去尾的序列前面加两个后面加两个，然后原来的序列就变成了去首去尾的序列。

时间复杂度 $O(\sum Q \log \sum Q)$。

# code
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int T,q,t,x,y,sum[2],L[2],R[2];
multiset<int> s[2],c[2];
void add_front(int a,int b,int op)
{
	if(L[op]==1e9)
	{
		sum[op]+=b;
        c[op].insert(a);
		s[op].insert(b);
		L[op]=b,R[op]=a;
	}
	else
	{
		sum[op]+=a;
		s[op].insert(a); 
		auto i=s[op].begin();
		sum[op]-=(*i);
        c[op].insert((*i));
		s[op].erase(i);
		s[op].insert(b);
		sum[op]+=b;
		L[op]=b;
	}
	return;
}
void add_back(int a,int b,int op)
{
	if(R[op]==1e9)
	{
		sum[op]+=a;
		s[op].insert(a);
        c[op].insert(b);
		L[op]=a,R[op]=b;
	}
	else
	{
        c[op].insert(a);
		auto i=prev(c[op].end());
		sum[op]+=(*i);
        s[op].insert((*i));
        c[op].erase(i);
        c[op].insert(b);
		R[op]=b; 
	}
	return;
}
void solve()
{
	cin>>q;
	sum[0]=sum[1]=0;
    L[0]=L[1]=R[0]=R[1]=1e9;
	s[0].clear(),s[1].clear(),c[0].clear(),c[1].clear();
	for(int i=1;i<=q;i++)
	{
		cin>>t>>x>>y;
		if(t==1)
		{
            if(L[0]!=1e9)
			{
				add_front(L[0],x,1);
			}
			add_front(x,y,0);
		}
		if(t==3)
		{
            if(R[0]!=1e9)
			{
				add_back(R[0],x,1);
			}
			add_back(x,y,0);
		}
		if(t==2)
		{
			swap(s[0],s[1]);
            swap(c[0],c[1]);
			swap(sum[0],sum[1]);
			swap(L[0],L[1]);
			swap(R[0],R[1]);
			if(L[1]!=1e9)
            {
                add_front(L[1],x,0);
			    add_back(R[1],y,0); 
            }
            else
            {
                L[0]=x,R[0]=y;
                s[0].insert(x);
                c[0].insert(y);
                sum[0]+=x;
            }
		}
		cout<<sum[0]<<"\n";
	}
	return;
}
signed main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
	cin>>T;
	while(T--)
	{
		solve();
	}
	return 0;
}
```
