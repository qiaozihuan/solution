## 思路
1. 将区间按权值从小到大排序。
1. 枚举，将该区间权值作为最小值，后在线段树上查询最大值。枚举后，则删掉此区间（去掉在线段树上的贡献）。
1. 对于每个区间，变量 $m$ 为不包含左右边界划分的最大权值，$lm$ 为不包含右边界元素划分的最大权值，$mr$ 为不包含左边界元素划分的最大权值，$lmr$ 为包含左右边界元素划分的最大权值，则可在 $O(1)$ 内合并两个区间的信息。合并时，考虑两区间交界处包含左区间右边界，和右区间左边界的区间贡献。
1. 每删掉一个区间，线段树上仅有包含该区间的区间受影响，所以更新的时间复杂度只要 $O(\log n)$。

总时间复杂度 $O(n \log n)$。
## 代码
```
#include<bits/stdc++.h>
using namespace std;
inline int read()
{
	int s=0,w=1;
	char ch=getchar();
	while(ch<'0'||ch>'9')
	{
		if(ch=='-')w=-1;
		ch=getchar();
	}
	while(ch>='0'&&ch<='9')
	{
		s=s*10+ch-'0';
		ch=getchar();
	}
	return s*w;
}
long long ans,a[10000005][5];
int t,n,n2;
struct aaa
{
	long long m,lm,mr,lmr;
}s[40000005];
struct aa
{
    int x,y;
    bool operator<(aa b)
	{
		return a[x][y]<a[b.x][b.y];
	}
}b[20000005];
void pd(int u,int l,int r)
{
    s[u].m=min(max(a[((l+r)>>1)][1],max(s[(u<<1)].m,s[(u<<1|1)].m)),max(s[(u<<1)].mr,s[(u<<1|1)].lm));
    s[u].lm=min(max(a[((l+r)>>1)][1],max(s[(u<<1)].lm,s[(u<<1|1)].m)),max(s[(u<<1)].lmr,s[(u<<1|1)].lm));
    s[u].mr=min(max(a[((l+r)>>1)][1],max(s[(u<<1)].m,s[(u<<1|1)].mr)),max(s[(u<<1)].mr,s[(u<<1|1)].lmr));
    s[u].lmr=min(max(a[((l+r)>>1)][1],max(s[(u<<1)].lm,s[(u<<1|1)].mr)),max(s[(u<<1)].lmr,s[(u<<1|1)].lmr));
}
void df(int u=1,int l=0,int r=n-1)
{
    if(l==r)
	{
		s[u].m=99999999;
		s[u].lm=s[u].mr=-99999999;
		s[u].lmr=a[l][0];
		return;
	}
    df((u<<1),l,((l+r)>>1));
	df((u<<1|1),((l+r)>>1)+1,r);
	pd(u,l,r);
}
void work(int p,int u=1,int l=0,int r=n-1)
{
    if(l==r)
	{
		s[u].m=99999999;
		s[u].lm=s[u].mr=-99999999;
		s[u].lmr=a[l][0];
		return;
	}
    if(p<=((l+r)>>1))
	{
		work(p,(u<<1),l,((l+r)>>1))	
	}
	else 
	{
		work(p,(u<<1|1),((l+r)>>1)+1,r);
	}
	pd(u,l,r);
}
int main()
{
	t=read();
    for(int ll=1;ll<=t;ll++)
	{
        n=read();
        for(int i=0;i<n;i++)
		{
			a[i][0]=read();
		}
        for(int i=0;i<n-1;i++)
		{
			a[i][1]=a[i][0]+a[i+1][0];
		}
        a[n-1][1]=99999999;
        df();
        n2=0;
        for(int i=0;i<n;i++)
		{
			b[n2++]={i,0};
			b[n2++]={i,1};
		}
        sort(b,b+n2);
        ans=99999999;
        for(int i=0;i<n2&&s[1].lmr!=9999999;i++)
		{
            ans=min(ans,s[1].lmr-a[b[i].x][b[i].y]);
            a[b[i].x][b[i].y]=99999999;
			work(b[i].x);
        }
        cout<<ans<<endl;
    }
    return 0;
}
```
