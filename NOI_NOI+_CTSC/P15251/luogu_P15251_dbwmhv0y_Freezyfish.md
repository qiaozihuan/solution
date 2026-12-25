~~模拟赛的时候少写了个质数狂挂 85 分……~~
## 思路
考虑正难则反，求含有平方因子的数的个数。

先做没有修改的情况。

你发现他的平方因子 $p^2$ 中 $p\leq 100$，你就直接记录前缀有多少个数含小于 100 的质数的平方因子。为什么记录质数即可？因为如果某个数有一个非质数平方因子 $g^2$，那么他也一定有一个平方因子 $p^2$，满足 $p$ 是 $g$ 的因数。

你发现会算重，就考虑容斥。

容斥看着状态很多，但其实他也要满足 $\leq 100$，所以一共只有 60 种，每次查询直接遍历容斥即可。

至于修改，你只关心前缀情况，且每次修改后都会只对一个后缀产生影响，因此用一个树状数组代替前缀数组即可。
## 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int read()
{
    int t=1,x=0;
    char ch=getchar();
    while(ch<'0'||ch>'9')
    {
        if(ch=='-') t=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9')
    {
        x=x*10+ch-'0';
        ch=getchar();
    }
    return t*x;
}
#define low(x) x&(-x)
const int N=5e5+15;
int a[N];
int p[61]= {0,2,3,5,7,11,13,17,19,23,29,31,37,41,43,47,53,59,61,67,71,73,79,83,89,97,6,10,14,30,42,70,22,15,21,35,26,34,38,46,58,62,74,82,86,94,33,39,51,69,87,93,55,65,85,95,77,91,66,78,57};//前25个是单纯质数，后面的是容斥（模拟赛我少写了个57……）
int cnt[61];//是经典容斥，质数个数为奇数时是正贡献，否则是负贡献。
int n,q;
//-------------------------------------------------------树状数组喵
int t[N][61];
void change(int x,int k,int a)
{
    x=n-x+1;
    for(;x<N-10;x+=low(x))
    {
        t[x][k]+=a;
    }
}

int query(int x,int k)
{
    int res=0;
    int d=n;
    for(;d;d-=low(d))
    {
        res+=t[d][k];
    }
    x=n-x;
    for(;x;x-=low(x))
    {
        res-=t[x][k];
    }
    return res;
}
//-------------------------------------------------------
signed main()
{
    // freopen("ex_free2.in","r",stdin);
    n=read(),q=read();
    for(int i=1;i<=n;i++)
    {
        a[i]=read();
        for(int j=1;j<=60;j++)
        {
            if(a[i]%(p[j]*p[j])==0)
            {
                change(i,j,1);
            }
            // f[i][j]+=f[i-1][j];
        }
    }
    for(int i=1;i<=25;i++) cnt[i]=1;
    for(int i=26;i<=60;i++)
    {
    	for(int j=1;j<=25;j++)
    	{
    		for(int k=1;k<=25;k++)
    		{
    			if(p[i]==p[j]*p[k])cnt[i]=-1;
    			if(p[i]==p[j]*p[k]*2)cnt[i]=1;
			}
		}
        // cout<<cnt[i]<<" ";
	}
    // cnt[60]=-1;
    while(q--)
    {
        char c;
        cin>>c;
        if(c=='Q')
        {
            int a=read(),b=read();
            if(a>b)
            {
                puts("0");
                continue;
            }
            int ans=0;
            for(int i=1;i<=60;i++)
            {
                int res=(query(b,i)-query(a-1,i));
                // cout<<p[i]<<" "<<res<<"\n";
                ans+=cnt[i]*(res)*(res+1)/2;
            }
            // cout<<ans<<"->\n";
            printf("%lld\n",(b-a+1)*(b-a+2)/2-ans);
        }
        else{
            int x=read(),y=read();
            for(int i=1;i<=60;i++)
            {
                if(a[x]%(p[i]*p[i])==0)change(x,i,-1);
            }
            a[x]=y;
            for(int i=1;i<=60;i++)
            {
                if(a[x]%(p[i]*p[i])==0)change(x,i,1);
            }
        }
    }
    return 0;
}
/*
3 1
3887 2743 6498 
Q 1 3

*/
```
