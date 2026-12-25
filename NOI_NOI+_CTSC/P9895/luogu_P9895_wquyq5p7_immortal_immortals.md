## 思路
1. 将所有点按 $x$ 坐标从小到大排序，分别算出空投左边的点和右边的点到空投的曼哈顿距离(相对的)。
1. 从左往右扫一遍 $x$ 值，每扫到一个 $x$ 值，将所有相同 $x$ 值的点的曼哈顿距离加上，若之前没有在此距离上存活的点，则此点存活。否则此距离上的点全部完蛋。同时记录每个 $x$ 值有多少存活的点。
1. 再从右往左扫一遍。
1. 再扫一遍 $x$ 值，取左边存活的点 $+$ 右边存活的点 $+$ 横坐标为 $x$ 的点的最大值作为答案。

时间复杂度 $O(t \times n)$。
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
struct aa
{
    int x,y;
    bool operator<(aa b)
	{
		return x<b.x;
	}
}a[100005];
int t,n,yy,mi,im,ans1,ans2,mh[2][100005],f[200010],js[3][100005];
int main()
{
    t=read();
    for(int ll=1;ll<=t;ll++)
	{
        memset(js,0,sizeof js);
        cin>>n>>yy;
        for(int i=1;i<=n;i++)
		{
			a[i].x=read();
			a[i].y=read();
			a[i].x++;
		}
        sort(a+1,a+1+n);
		mi=a[1].x;
		im=a[n].x;
        for(int i=1;i<=n;i++)
		{
            mh[0][i]=abs(yy-a[i].y)-a[i].x+100000;
            mh[1][i]=abs(yy-a[i].y)+a[i].x;
        }
        memset(f,0,sizeof(f));
        for(int i=mi,j=1,k;i<=im;i++)
		{
            js[0][i]=js[0][i-1];
            k=j;
            for(;j<=n&&a[j].x==i;j++)
			{
                if(f[mh[0][j]]==0)
				{
					f[mh[0][j]]=1;
					js[0][i]++;
				}
                else if(f[mh[0][j]]==1)
				{
					f[mh[0][j]]=-1;
					js[0][i]--;
				}
            }
            j=k;
            for(;j<=n&&a[j].x==i;j++)
			{
				if(f[mh[0][j]]==-1)
				{
					f[mh[0][j]]=0;
				}
			}
        }
        memset(f,0,sizeof(f));
        for(int i=im,j=n,k;i>=mi;i--)
		{
            js[1][i]=js[1][i+1];
            k=j;
            for(;j>=1&&a[j].x==i;j--) 
			{
                if(f[mh[1][j]]==0)
				{
					f[mh[1][j]]=1;
					js[1][i]++;
				}
                else if(f[mh[1][j]]==1)
				{
					f[mh[1][j]]=-1;
					js[1][i]--;
				}
            }
            j=k;
            for(;j>=1&&a[j].x==i;j--)
			{
				if(f[mh[1][j]]==-1)
				{
					f[mh[1][j]]=0;
				}
			}
        }
        for(int i=1;i<=n;i++)
		{
			js[2][a[i].x]++;
		}
		ans1=-99999999,ans2=99999999;
        for(int i=mi-1;i<=im+1;i++)
		{
            ans1=max(ans1,js[0][i-1]+js[1][i+1]+js[2][i]);
            ans2=min(ans2,js[0][i-1]+js[1][i+1]+js[2][i]);
        }
        printf("%d %d\n",ans2,ans1);
    }
    return 0;
}
```
