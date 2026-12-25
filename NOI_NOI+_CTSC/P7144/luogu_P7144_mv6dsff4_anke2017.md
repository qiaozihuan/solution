### 闲话

又卡上最优解了。嘻嘻。

## 正题

首先，我们发现这个游戏的状态数很少。（血量等值的范围都不大），考虑**记忆化搜索**。

经过整理，当前局面有如下变量：

* 双方血量（$20\times20$ 种）
* 双方牌数（$4\times4$ 种）
* 我方已（未）攻击的，二血或一血牌数量（由于有最多四张牌的限制，只有 $15\times15$ 种）
* 对方二血或一血牌数量（$15$ 种）
* 我方的攻击和出牌次数（$6$ 种）
* 我方是否可以结束回合（我方本回合是否已执行操作）（两种）

全部乘起来后，我们发现状态数只有 $2.59\times10^8$ 种，在时限内可以跑完。再加上第三条中，实际没有那么多的方案数，正常是没事的。

---

不过，大佬说他出事了！他说死因是时间爆了。

于是，我们把放牌的两步后结果也加入记忆化。常数大幅减小，可通过。

但，这就是极限了吗？

我们知道，如果有 $\le6$ 个参数，就可以用寄存器保存它们，超过六个就不行。

我们的函数原来有太多参数了，需要压缩一下：

- 把双方手牌情况合并为一个参数（高 $2$ 位为对方手牌，低 $2$ 位为自己手牌，以方便操作）
- 把刚才的出牌状态和操作状态合并为一个参数。

我们发现，还有很多个参数，而且压缩其他参数都会有一些（数组的）内存浪费。  
那么就把我方牌和对方牌压缩吧。

再加上剪枝：所有牌均攻击过了才能结束回合，我们的代码遥遥领先，成功拿下最优解。

代码：
```cpp
#include<bits/stdc++.h>

using namespace std;

#define double float//节省空间，本题精度要求不高
#define int unsigned int//听说能卡常？

#define cerr clog
//#define debug

#ifdef ONLINE_JUDGE
#undef debug
#endif
inline char nc()
{
    static char buf[1000000],*p1=buf,*p2=buf;
    return p1==p2&&(p2=(p1=buf)+fread(buf,1,1000000,stdin),p1==p2)?EOF:*p1++;
}
inline int read()
{
    char a;
    a=nc();
    int flag=0;
    while(!isdigit(a)){if(a=='-')flag=1;a=nc();}
    int n=0;
    while(isdigit(a))
    {
    	n=(n<<1)+(n<<3);
        n+=(int)(a^48);
        a=nc();
    }
    if(flag==0)return n;
    else return -n;
}
inline int read1()//读入一个小于等于 10 的正数
{
    char a=nc();
    while(!isdigit(a))a=nc();
    return a^48;
}

float ans[20][20][16][225][15][12];
bool have_ans[20][20][16][225][15][12];
float now[20][20][16][225][15][6];
bool have_now[20][20][16][225][15][6];

//ans:n,m,crd1 and crd2(num_rar),seta(crd_rar),setb,state
//now:n,m,crd1 and crd2(num_rar),seta,setb,state
//一些对状态操作的辅助函数
__inline int num_rar(int a,int b){return (a<<2)+b;}
__inline int crd2_rar(int a,int b){return (a<<4)+b;}
__inline int get_hash(int a,int b){return (a*(11-a)>>1)+b;}
__inline int state_rar(int x,int can_jmp){return (x<<1)+can_jmp;}
__inline int get_anum(int x){static constexpr int the_table[]={0,0,0,0,0,1,1,1,1,2,2,2,3,3,4};return the_table[x];}
__inline int get_bnum(int x){static constexpr int the_table[]={0,1,2,3,4,0,1,2,3,0,1,2,0,1,0};return the_table[x];}
__inline int get_sum(int x){static constexpr int the_table[]={0,1,2,3,4,1,2,3,4,2,3,4,3,4,4};return the_table[x];}
__inline int get_down(int x){return x+get_anum(x)-5;}
__inline int get_down2(int x){return x+get_anum(x)-6;}
__inline int get_up2(int x){return x+5-get_anum(x);}

float get_ans(int n,int m,int crd_rar,int seta,int setb,int state);

//crdrar:others,mine
//seta:notused_2,notused_1,used_2,used_1
//setb:_2,_1

int o;
//这个函数的最后一个参数，高位是已操作次数（有限制的操作的次数），低 2 位是剩余次数
float get_now(int n,int m,int crd_rar,int seta,int setb,int state)
{
	if(n>20)return 0;if(m>20)return 1;//因为是 unsigned 数，这个是在判断溢出，也就是血量是否为负
	if(!(state&3))return get_ans(n,m,crd_rar,crd2_rar((seta>>4),get_hash(get_anum(seta&0xf)+1,get_bnum(seta&0xf))),setb,(state>>1)+3);
	if((state&3)==1)if(have_now[n][m][crd_rar][seta][setb][state>>2])return now[n][m][crd_rar][seta][setb][state>>2];
	int tot=2+get_sum(seta>>4)+get_sum(seta&0xf)+get_sum(setb);
	float tmp=0;
	tmp+=get_now(n-1,m,crd_rar,seta,setb,state-1);
	tmp+=get_now(n,m-1,crd_rar,seta,setb,state-1);
	if(get_anum(seta>>4))tmp+=get_anum(seta>>4)*get_now(n,m,crd_rar,crd2_rar(get_down(seta>>4),seta&0xf),setb,state-1);
	if(get_bnum(seta>>4))tmp+=get_bnum(seta>>4)*get_now(n,m,crd_rar,seta-16,setb,state-1);
	if(get_anum(seta&0xf))tmp+=get_anum(seta&0xf)*get_now(n,m,crd_rar,crd2_rar(seta>>4,get_down(seta&0xf)),setb,state-1);
	if(get_bnum(seta&0xf))tmp+=get_bnum(seta&0xf)*get_now(n,m,crd_rar,seta-1,setb,state-1);
	if(get_anum(setb))tmp+=get_anum(setb)*get_now(n,m,crd_rar,seta,get_down(setb),state-1);
	if(get_bnum(setb))tmp+=get_bnum(setb)*get_now(n,m,crd_rar,seta,setb-1,state-1);
	tmp/=tot;
	#ifdef debug
	cerr<<n<<' '<<m<<' '<<crd_rar<<' '<<seta<<' '<<setb<<' '<<state<<' '<<tmp<<" now\n";
	#endif
	if((state&3)!=1)return tmp;
	have_now[n][m][crd_rar][seta][setb][state>>2]=1,now[n][m][crd_rar][seta][setb][state>>2]=tmp;
	return tmp;
}
//这个函数则是高位为操作次数，最低位为是否已操作过
float get_ans(int n,int m,int crd_rar,int seta,int setb,int state)
{
	if(n>20)return 0;if(m>20)return 1;
	if(have_ans[n][m][crd_rar][seta][setb][state])return ans[n][m][crd_rar][seta][setb][state];
	float &res=ans[n][m][crd_rar][seta][setb][state];
	//end
	if((state&1)&&seta<16)res=max(res,1-get_ans(m,n,min((crd_rar>>2)+1,3u)+((crd_rar&3)<<2),crd2_rar(setb,0),get_hash(get_anum(seta>>4)+get_anum(seta&0xf),get_bnum(seta>>4)+get_bnum(seta&0xf)),0));
	//skill
	if(n>=2&&((crd_rar&3)!=3)&&(state>>1)!=o)res=max(res,get_ans(n-2,m,crd_rar+1,seta,setb,(state|1)+2));
	//use
	if(get_sum(seta>>4)+get_sum(seta&0xf)<4&&(crd_rar&3)&&(state>>1)!=o)res=max(res,get_now(n,m,crd_rar-1,seta,setb,((state>>1)<<2)+3));
	//attack
	if(get_anum(seta>>4))
	{
		if(get_anum(setb))res=max(res,get_ans(n,m,crd_rar,crd2_rar(get_down2(seta>>4),seta&0xf),get_down2(setb),state|1));
        if(get_bnum(setb))res=max(res,get_ans(n,m,crd_rar,crd2_rar(get_down2(seta>>4),seta&0xf),setb-1,state|1));
		res=max(res,get_ans(n,m-3,crd_rar,crd2_rar(get_down2(seta>>4),get_up2(seta&0xf)),setb,state|1));
	}
	if(get_bnum(seta>>4))
	{
		if(get_anum(setb))res=max(res,get_ans(n,m,crd_rar,crd2_rar((seta>>4)-1,seta&0xf),get_down2(setb),state|1));
        if(get_bnum(setb))res=max(res,get_ans(n,m,crd_rar,crd2_rar((seta>>4)-1,seta&0xf),setb-1,state|1));
		res=max(res,get_ans(n,m-3,crd_rar,crd2_rar((seta>>4)-1,(seta&0xf)+1),setb,state|1));
	}
	have_ans[n][m][crd_rar][seta][setb][state]=1;
	#ifdef debug
	cerr<<n<<' '<<m<<' '<<crd_rar<<' '<<seta<<' '<<setb<<' '<<state<<' '<<res<<" ans\n";
	#endif
	return res;
}

int tmpa[2],tmpb[2];

signed main()
{
	#ifdef debug
	freopen("debug.txt","w",stderr);
	#endif
	int t;t=read(),o=read1();
	int n,m;int c;int p,q;
	while(t--)
	{
		tmpa[0]=(tmpa[1]=(tmpb[0]=(tmpb[1]=0)));
		n=read(),m=read();
		c=read1();while(c--){tmpb[read1()-1]++;}
		c=read1();while(c--){tmpa[read1()-1]++;}
		p=read1(),q=read1();
		printf("%.9f\n",get_ans(n-1,m-1,num_rar(p,min(3u,q+1)),crd2_rar(get_hash(*(tmpa+1),*(tmpa)),0),get_hash(*(tmpb+1),*tmpb),0));
	}
	return 0;
}
```
有趣的是，快读似乎优化并不明显。谁知道怎么回事吗？
