CDQ 模版题，赛时没写出三维偏序，大区一条。
## 做法
考虑为什么只有 $4$ 种数，如果只用两种数该怎么做。

两种数的话就是做一个前缀和，然后分别计算每个数为众数时的情况。将当前要计算最大众数区间的数看作 $1$，另一个看作 $-1$。那么就是要找和为正的最大区间。

将问题变成四种数，那么非当前计算众数的数就有 $4$ 种。考虑每种数在区间内数量是否达到了众数数量，于是做三个前缀和。记作 $s_i,t_i,h_i$，是分别将另外三种数各自看作 $-1$，剩下两种看作 $0$，计算众数的数看作 $1$ 的三个前缀和数组。

枚举众数区间的 $l$，相当于要找到最大的 $r$ 满足。$s_r>s_{l-1},t_r>t_{l-1},h_r>h_{l-1}$。然后将 $r-l+1$ 贡献给答案。

正常来说将 $a_i$ 看作 $(s_i,t_i,h_i,i)$ 的四元组，做四位数点即可。但注意到即使找出的 $r<l$ 也不影响答案，因为是取最大值。所以将它变成一个三维偏序问题，前三维统计严格偏序元组之间 $j-i+1$ 的最大值即可。

然后就是 CDQ 的板子了，注意这里要严格偏序，所以按照 $s_i$ 排序时，如果 $a_{x}=a_{y}$。说明 $x,y$ 两个元组之间没有严格偏序关系，那么将 $i$ 小的排在前面。这要虽然这两对元组还是会统计到贡献里面，但因为 $i$ 小的排在前面，贡献负数不会影响答案。

## 代码
::::success[Accepted code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=2e5+10;
queue<int>ktz;
struct BIT{
	int mx[N],n;
	void clear()
	{
		for(int i=1;i<=n;i++)mx[i]=0;
	}
	void updata(int x,int p)
	{
		for(;x<=n;x+=(x&(-x)))
		{
			ktz.push(x);
			mx[x]=max(mx[x],p);
		}
	}
	int ask(int x)
	{
		int res=0;
		for(;x;x-=(x&(-x)))
		{
			res=max(res,mx[x]);
		}
		return res;
	}
}A;
int s[N],t[N],h[N],tot[10],idx[10];
struct DT{
	int x,y,z,i;
}f[N];
int n,a[N];
bool cmp(DT x,DT y)
{
	if(x.x==y.x)
	{
		return x.i<y.i;//编号小的排前面，贡献不影响答案
	}
	return x.x>y.x;
}
int ans;
void cdq(int l,int r)
{
	int mid=(l+r)/2;
	if(l==r)return ;
	cdq(l,mid);
	cdq(mid+1,r);
	
	A.n=2*n;
	
	queue<DT>nw;
	int p1=l,p2=mid+1;
	queue<int>ned;
	while((int)nw.size()<r-l+1)
	{
		if(p1>mid)
		{
			nw.push(f[p2]);
			p2++;
            ned.push(nw.size());
		}
		else if(p2>r)
		{
			nw.push(f[p1]);
			p1++;
		}
		else if(f[p1].y>f[p2].y)
		{
			nw.push(f[p1]);
			p1++;
		}
		else if(f[p1].y==f[p2].y&&f[p1].i<f[p2].i)
		{
			nw.push(f[p1]);
			p1++;
		}
		else
		{
			nw.push(f[p2]);
			p2++;
            ned.push(nw.size());
		}
	}
	for(int i=l;i<=r;i++)
	{
		f[i]=nw.front();nw.pop();
		if(ned.size()&&l+ned.front()-1==i)
        {
            ans=max(ans,A.ask(2*n-f[i].z)-f[i].i);
            ned.pop();
        }
		else A.updata(2*n+1-f[i].z,f[i].i);
	}
	while(ktz.size())
	{
		A.mx[ktz.front()]=0;
		ktz.pop();
	}
}

void solve()//[1,2n] (x,y,z,i)  
{
	ans=0;
	sort(f+1,f+n+1,cmp);
	cdq(1,n);
}
signed main()
{
	// freopen("nan.in","r",stdin);
	// freopen("nan.out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++)cin>>a[i];

	for(int P=0;P<=3;P++)
	{
		memset(s,0,sizeof s);
		memset(t,0,sizeof t);
		int tim=0;
		for(int i=0;i<=3;i++)
		{
			if(i==P)idx[P]=0;
			else idx[i]=++tim;
		}
		bool flag=true;
		for(int i=1;i<=n;i++)
		{
			if(P==a[i])
			{
				flag=false;
				break;
			}
		}
		if(flag)
		{
			cout<<"0 ";
			continue;
		}
		
		int res=0;
		for(int i=1;i<=n;i++)
		{
			if(idx[a[i]]==0)
			{
				s[i]=s[i-1]+1;
				t[i]=t[i-1]+1;
				h[i]=h[i-1]+1;
			}
			if(idx[a[i]]==1)
			{
				s[i]=s[i-1]-1;
				t[i]=t[i-1];
				h[i]=h[i-1];
			}
			if(idx[a[i]]==2)
			{
				s[i]=s[i-1];
				t[i]=t[i-1]-1;
				h[i]=h[i-1];
			}
			if(idx[a[i]]==3)
			{
				s[i]=s[i-1];
				t[i]=t[i-1];
				h[i]=h[i-1]-1;
			}
			if(s[i]>0&&t[i]>0&&h[i]>0)res=max(res,i);
		}
        
        
		
		for(int i=1;i<=n;i++)
		{
			f[i].i=i;
			f[i].x=s[i]+n;
			f[i].y=t[i]+n;
			f[i].z=h[i]+n;
		}
		solve();
        cout<<max(ans,res)<<" ";
	}
    return 0;
}
```
::::
