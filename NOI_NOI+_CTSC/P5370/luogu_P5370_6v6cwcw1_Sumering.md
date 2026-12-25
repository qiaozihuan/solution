发现飞机可以拆成三带打，其余牌型除了三带和四带都可以拆成单牌打。

爆搜所有可能的手牌，发现总数只有几百万非常少。考虑到存在三张及以上相同的很少，继续爆搜九条可怜三带和四带的出牌。

对于四带，肯定贪心找到能压的最小的压。但三带就不一定了，如果贪心可能会选掉四张相同牌中的三张，导致对子数量减少。

所以三带的压牌也需要爆搜。然后再枚举三带二和三带一的数量，贪心带掉对应数量的对子和单牌（九条可怜优先带大的，××网友优先带小的）。最后用后缀和判一下都出单牌是否能出完即可。

这样比较卡常。发现**两人相邻后缀和之差**（压牌必须严格大于）的 $\max$ 就是至少要带掉的牌的数量，带二会带掉四张牌，带一会带掉两张牌。在搜出手牌后我们预处理后缀中能三带的数量（××网友的牌不变，在最开始预处理），同时维护至少还需要几次带二，加上可行性剪枝（两人都要能带）。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 16
#define For(i,x,y)for(i=x;i<=(y);i++)
#define Down(i,x,y)for(i=x;i>=(y);i--)
#define Mems(i,j)memset(i,j,sizeof i)
#define Memc(i,j)memcpy(i,j,sizeof i)
int num[N],num_[N],NUM[N],H1[N],H2[N],CCC[N],CCCC[N],DDD[N],DDDD[N],suf[N],suf_[N],tot,H;
int single()
{
	int i,ret=0;
//	For(i,1,15)cerr<<H1[i]<<' '<<H2[i]<<endl;
	Down(i,13,1)H1[i]+=H1[i+1],H2[i]+=H2[i+1];
	For(i,1,14)ret=max(ret,H2[i]-H1[i+1]);
	return ret;
}
bool pd()
{
	int i,j;
	For(i,1,12)
	if(CCCC[i])
	{
		CCCC[i]=0;
		For(j,i+1,12)
		if(NUM[j]==4)break;
		if(j>12)return 0;
		NUM[j]=0;
		CCCC[0]++;
		return pd();
	}
	For(i,1,12)
	if(CCC[i])
	{
		CCC[i]=0,CCC[0]++;
		For(j,i+1,12)
		if(NUM[j]>=3)
		{
			NUM[j]-=3;
			if(pd())return 1;
			NUM[j]+=3;
		}
		CCC[i]=1,CCC[0]--;
		return 0;
	}
	int tmp;
	For(j,max(CCC[0]+H/2,0),CCC[0])
	{
		Memc(H1,NUM),Memc(H2,num);
		tmp=j;
		Down(i,12,1)
		while(tmp&&H2[i]>=2)tmp--,H2[i]-=2;
		if(tmp)break;
		tmp=j;
		For(i,1,12)
		while(tmp&&H1[i]>=2)tmp--,H1[i]-=2;
		if(tmp)break;
		tmp=CCC[0]-j+CCCC[0]*2;
		Down(i,14,1)
		while(tmp&&H2[i])tmp--,H2[i]--;
		tmp=CCC[0]-j+CCCC[0]*2;
		For(i,1,14)
		while(tmp&&H1[i])tmp--,H1[i]--;
		if(!single())return 1;
	}
	return 0;
}
bool with(int k)
{
	if(k>14)
	{
		if(H>0)return 0;
		Memc(NUM,num_),Memc(CCC,DDD),Memc(CCCC,DDDD);
		return pd();
	}
	if(min(suf[k],suf_[k+1])*4<H)return 0;
	bool bo;
	if(num[k]>=3)
	{
		num[k]-=3,DDD[k]=1,H-=4;
		bo=with(k+1);
		num[k]+=3,DDD[k]=0,H+=4;
		if(bo)return 1;
	}
	if(num[k]==4)
	{
		num[k]=0,DDDD[k]=1,H-=4;
		bo=with(k+1);
		num[k]=4,DDDD[k]=0,H+=4;
		if(bo)return 1;
	}
	return with(k+1);
}
void dfs(int now,int k)
{
	int i;
	if(!now)
	{
		Memc(H1,num_),Memc(H2,num);
		H=single();
		Down(i,12,1)suf[i]=suf[i+1]+(num[i]>=3);
		tot+=with(1);
		return;
	}
	if(k>14)return;
//	Down(i,(k>12?1:4)-num_[k],0)
	For(i,0,(k>12?1:4)-num_[k])
	if(now>=i)
	{
		num[k]=i;
		dfs(now-i,k+1);
		num[k]=0;
	}
}
int main()
{
	int i;
	string str;
	while(cin>>str)
	{
		for(auto ch:str)
		switch(ch)
		{
			case'W':num_[14]++;
			break;
			case'w':num_[13]++;
			break;
			case'2':num_[12]++;
			break;
			case'A':num_[11]++;
			break;
			case'K':num_[10]++;
			break;
			case'Q':num_[9]++;
			break;
			case'J':num_[8]++;
			break;
			case'T':num_[7]++;
			break;
			default:num_[ch-'3']++;
		}
		Down(i,12,1)suf_[i]=suf_[i+1]+(num_[i]>=3);
		dfs(17,1);
		cout<<tot<<endl;
		tot=0;
		Mems(num_,0);
	}
	return 0;
}
```
