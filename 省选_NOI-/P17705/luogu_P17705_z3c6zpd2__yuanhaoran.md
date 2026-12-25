蒟蒻第一次打大模拟，完全没手感。

按照题意模拟即可。

我维护了每个人有哪些牌，筹码数，是否跟注和是否全下。

需要注意的地方：

1. Ace 的大小，除了题目提醒的，注意第三位 Wild-tang-Bill Hickok 的点数差值小于 $3$ 的限制中 Ace 与 King 的点数差值为 $1$。
2. 输入格式，每一行有且只有 $15$ 个数，要存还有几个数没有输入，把这一行没输入的都输进来。

其余应该就没了。

第一次打大模拟，格式不好，码风也很丑，轻喷。

```c++
#include<bits/stdc++.h>
using namespace std;
int T,rs,qs,wdr;
struct node
{
	int u[53],uu[16];
	int s;
	int qp,qx;
	int gp()//高牌 
	{
		if(u[1]||u[14]||u[27]||u[40])return 1;
		int x=0;
		for(int i=2;i<=52;i++)if(u[i]&&(i-1)%13+1>x)x=(i-1)%13+1;
		return x;
	}
	int yd()//一对 
	{
		if(u[1]+u[14]+u[27]+u[40]>1)return 1;
		int x=0;
		for(int i=2;i<=13;i++)uu[i]=0;
		for(int i=1;i<=52;i++)if(u[i])uu[(i-1)%13+1]++;
		for(int i=2;i<=13;i++)if(uu[i]>1)x=max(x,i);
		return x;
	}
	int st()//三条 
	{
		if(u[1]+u[14]+u[27]+u[40]>2)return 1;
		int x=0;
		for(int i=2;i<=13;i++)uu[i]=0;
		for(int i=1;i<=52;i++)if(u[i])uu[(i-1)%13+1]++;
		for(int i=2;i<=13;i++)if(uu[i]>2)x=max(x,i);
		return x;
	}
	int sz()//顺子 
	{
		int x=0;
		for(int i=1;i<=13;i++)uu[i]=0;
		for(int i=1;i<=52;i++)if(u[i])uu[(i-1)%13+1]++;
		for(int i=1;i<=9;i++)if(uu[i]&&uu[i+1]&&uu[i+2]&&uu[i+3]&&uu[i+4])x=max(x,i+4);
		if(uu[10]&&uu[11]&&uu[12]&&uu[13]&&uu[1])x=1;
		return x;
	}
	int th()//同花 
	{
		int x=0;
		for(int i=1;i<=4;i++)uu[i]=0;
		for(int i=1;i<=52;i++)if(u[i])uu[(i+12)/13]++;
		for(int i=1;i<=4;i++)if(uu[i]>4)
		{
			for(int j=1;j<=52;j++)
			{
				if((j+12)/13==i&&u[j])
				{
					if(x==1);
					else if(j==1||j==14||j==27||j==40)x=1;
					else x=max(x,(j-1)%13+1);
				}
			}
		}
		return x;
	}
	int bdqw()//B的期望理想牌条件 
	{
		int x=0;
		for(int i=1;i<=52&&!x;i++)
		{
			if(!u[i])
			{
				u[i]=1;
				if(sz()||th())x=1;
				u[i]=0;
			}
		}
		return x;
	}
	int szth()//公共牌4张同花 
	{
		for(int i=1;i<=4;i++)uu[i]=0;
		for(int i=1;i<=52;i++)if(u[i])uu[(i+12)/13]++;
		for(int i=1;i<=4;i++)if(uu[i]>3)return 1;
		return 0;
	}
	int wdsc()//W的点数差<3 
	{
		for(int i=1;i<=13;i++)uu[i]=0;
		for(int i=1;i<=52;i++)if(u[i])uu[(i-1)%13+1]++;
		for(int i=2;i<=13;i++)
		{
			if(uu[i]>1)return 1;
			if(uu[i]&&uu[i+1])return 1;
			if(uu[i]&&uu[i+2])return 1;
		}
		if(uu[1]>1)return 1;
		if(uu[13]&&uu[1])return 1;
		if(uu[12]&&uu[1])return 1;
		return 0;
	}
	int dsg()//第3高 
	{
		for(int i=1;i<=13;i++)uu[i]=0;
		for(int i=1;i<=52;i++)if(u[i])uu[(i-1)%13+1]++;
		int x=0;
		if(x+uu[1]>=3)return 1;
		x+=uu[1];
		for(int i=13;i>1;i--)
		{
			if(x+uu[i]>=3)return i;
			x+=uu[i];
		}
		return 0;
	}
	int zddp()//最大的牌 
	{
		int x=0,y;
		y=gp();
		if(y)x=max(x,100+y+(y==1)*20);
		y=yd();
		if(y)x=max(x,1000+y+(y==1)*20);
		y=st();
		if(y)x=max(x,10000+y+(y==1)*20);
		y=sz();
		if(y)x=max(x,100000+y+(y==1)*20);
		y=th();
		if(y)x=max(x,1000000+y+(y==1)*20);
		return x;
	}
}J,B,W,K,A,G;
int sr(){int x;cin>>x;return x;}
void JJ(int x)
{
	if(rs==1)return ;
	if(x==1)
	{
		for(int i=1;i<=52;i++)J.u[i]=0;
		J.qp=J.qx=0;
		if(J.s)J.u[sr()]++,J.u[sr()]++;
		else J.qp=1,rs--,wdr+=2;
		if(J.qp)return ;
		if(J.s<15)J.qp=1,rs--;
		else
		{
			int x=0,y=0;
			for(int i=1;i<=52&&!x;i++)if(J.u[i])x=i;
			for(int i=x+1;i<=52&&!y;i++)if(J.u[i])y=i;
			if(x>=1&&y<=13||x>13&&y<=26||x>26&&y<=39||x>39&&y<=52)J.s-=5;
			else J.qp=1,rs--;
		}
		return ;
	}
	if(x==2)
	{
		if(J.qp)return ;
		J.s-=5;
		return ;
	}
	if(x==3)
	{
		if(J.qp)return ;
		if(J.yd()||J.st()||J.sz()||J.th())J.s-=5;
		else J.qp=1,rs--;
	}
}
void BB(int x)
{
	if(rs==1)return ;
	if(x==1)
	{
		for(int i=1;i<=52;i++)B.u[i]=0;
		B.qp=B.qx=0;
		if(B.s)B.u[sr()]++,B.u[sr()]++;
		else B.qp=1,rs--,wdr+=2;
		if(B.qp)return ;
		if(B.s<15&&B.yd()!=1)B.qp=1,rs--;
		else
		{
			if(B.s<15)B.qx=1,B.s=0;
			else B.s-=5;
		}
		return ;
	}
	if(x==2)
	{
		if(B.qp)return ;
		if(B.qx)return ;
		if(B.yd()||B.st()||B.sz()||B.th()||B.bdqw())
		{
			B.s-=5;
		}
		else B.qp=1,rs--;
		return ;
	}
	if(x==3)
	{
		if(B.qp)return ;
		if(B.qx)return ;
		if(G.szth())B.qp=1,rs--;
		else B.s-=5;
	}
}
void WW(int x)
{
	if(rs==1)return ;
	if(x==1)
	{
		for(int i=1;i<=52;i++)W.u[i]=0;
		W.qp=W.qx=0;
		if(W.s)W.u[sr()]++,W.u[sr()]++;
		else W.qp=1,rs--,wdr+=2;
		if(W.qp)return ;
		if(W.gp()==1||W.wdsc())
		{
			if(W.s<15)W.qx=1,W.s=0;
			else W.s-=5;
		}
		else W.qp=1,rs--;
		return ;
	}
	if(x==2)
	{
		if(W.qp)return ;
		if(W.qx)return ;
		int x=G.yd();
		if(x&&!(W.u[x]-G.u[x]+W.u[x+13]-G.u[x+13]+W.u[x+26]-G.u[x+26]+W.u[x+39]-G.u[x+39]))
		{
			W.qp=1,rs--;
		}
		else W.s-=5;
		return ;
	}
	if(x==3)
	{
		if(W.qp)return ;
		if(W.qx)return ;
		W.s-=5;
	}
}
void KK(int x)
{
	if(rs==1)return ;
	if(x==1)
	{
		for(int i=1;i<=52;i++)K.u[i]=0;
		K.qp=K.qx=0;
		if(K.s)K.u[sr()]++,K.u[sr()]++;
		else K.qp=1,rs--,wdr+=2;
		if(K.qp)return ;
		int x=K.gp();
		if(x==1||x>11)
		{
			if(K.s<15)K.qx=1,K.s=0;
			else K.s-=5;
		}
		else K.qp=1,rs--;
		return ;
	}
	if(x==2)
	{
		if(K.qp)return ;
		if(K.qx)return ;
		int x=K.gp(),y=G.gp();
		if((y!=1&&(x==1||x>y))||K.u[y]-G.u[y]+K.u[y+13]-G.u[y+13]+K.u[y+26]-G.u[y+26]+K.u[y+39]-G.u[y+39])
		{
			K.s-=5;
		}
		else K.qp=1,rs--;
		return ;
	}
	if(x==3)
	{
		if(K.qp)return ;
		if(K.qx)return ;
		int x=K.yd(),y=G.dsg();
		if(K.st()||K.sz()||K.th()||(y!=1&&(x==1||x>y)))
		{
			K.s-=5;
		}
		else K.qp=1,rs--;
	}
}
void AA(int x)
{
	if(rs==1)
	{
		if(x==1)wdr+=2;
		return ;
	}
	if(x==1)
	{
		for(int i=1;i<=52;i++)A.u[i]=0;
		A.qp=A.qx=0;
		if(A.s)A.u[sr()]++,A.u[sr()]++;
		else A.qp=1,rs--,wdr+=2;
		if(A.qp)return ;
		if(rs==2)
		{
			if(A.s<15)A.qx=1,A.s=0;
			else A.s-=5;
		}
		else A.qp=1,rs--;
		return ;
	}
	if(x==2)
	{
		if(A.qp)return ;
		if(A.qx)return ;
		A.s-=5;
		return ;
	}
	if(x==3)
	{
		if(A.qp)return ;
		if(A.qx)return ;
		A.s-=5;
	}
}
void pdsf()
{
	int Jd,Bd,Wd,Kd,Ad,dd;
	Jd=Bd=Wd=Kd=Ad=dd=0;
	if(!J.qp)Jd=J.zddp();
	if(!B.qp)Bd=B.zddp();
	if(!W.qp)Wd=W.zddp();
	if(!K.qp)Kd=K.zddp();
	if(!A.qp)Ad=A.zddp();
	dd=max({Jd,Bd,Wd,Kd,Ad});
	qs-=J.s+B.s+W.s+K.s+A.s;
	if(dd==Ad){A.s+=qs;return ;}
	if(dd==Kd){K.s+=qs;return ;}
	if(dd==Wd){W.s+=qs;return ;}
	if(dd==Bd){B.s+=qs;return ;}
	if(dd==Jd){J.s+=qs;return ;}
}
int main()
{
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	J.s=B.s=W.s=K.s=A.s=100;
	cin>>T;
	while(T--)
	{
		while(wdr--)sr();
		rs=5,qs=500,wdr=0;
		for(int i=1;i<=52;i++)G.u[i]=0;
		JJ(1),BB(1),WW(1),KK(1),AA(1);
		if(rs==1)
		{
			pdsf(),wdr+=5;
			continue;
		}
		int x=sr();
		G.u[x]++,J.u[x]++,B.u[x]++,W.u[x]++,K.u[x]++,A.u[x]++;
		x=sr();
		G.u[x]++,J.u[x]++,B.u[x]++,W.u[x]++,K.u[x]++,A.u[x]++;
		x=sr();
		G.u[x]++,J.u[x]++,B.u[x]++,W.u[x]++,K.u[x]++,A.u[x]++;
		JJ(2),BB(2),WW(2),KK(2),AA(2);
		if(rs==1)
		{
			pdsf(),wdr+=2;
			continue;
		}
		x=sr();
		G.u[x]++,J.u[x]++,B.u[x]++,W.u[x]++,K.u[x]++,A.u[x]++;
		x=sr();
		G.u[x]++,J.u[x]++,B.u[x]++,W.u[x]++,K.u[x]++,A.u[x]++;
		JJ(3),BB(3),WW(3),KK(3),AA(3);
		pdsf();
	}
	cout<<J.s<<'\n'<<B.s<<'\n'<<W.s<<'\n'<<K.s<<'\n'<<A.s;
	return 0;
}
```
