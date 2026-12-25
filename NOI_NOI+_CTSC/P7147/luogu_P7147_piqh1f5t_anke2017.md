四天，十四小时，码量约平均码长，在和牌距离处调试了很久。

## 前情提要

做完猪国杀之后做这题（由于我对猪国杀的完成时长不满意）

## 正题

### 基本读入读出

我们需要一个结构体，存下一个人的牌。考虑到存储字符串不太方便，所以可以将一种牌独立的设一个编号。

#### 读入

用 `switch` 维护即可。

```cpp
int card_to_num(string s)
{
	switch(s.length())
	{
		case 1://字牌
			switch(s[0])
			{
				case 'Z':return 4;
				case 'F':return 5;
				case 'B':return 6;
				case 'N':return 7;
				case 'W':return 8;
				case 'S':return 9;
				case 'E':return 10;
				default:return 114514;//不会执行
			}
		case 2://普通牌
			switch(s[1])
			{
				case 'S':return 20-(s[0]-'0');
				case 'P':return 29-(s[0]-'0');
				case 'M':return 38-(s[0]-'0');
				default:return 9824;//不会执行
			}
		default://特殊牌
			switch(s[0])
			{
				case 'P':return 1;
				case 'R':return 2;
				case 'D':return 3;
				default:return 998244353;//不会执行
			}
	}
}
```

#### 输出

上面的转换把每一个牌都变成了一个数，而且在 $1\sim37$ 之间。所以直接开数组即可。

```cpp
const string num_to_card[]=
{
	"NULL","PASS","REVERSE","DOUBLE",//3
	"Z","F","B","N","W","S","E",//10
	"9S","8S","7S","6S","5S","4S","3S","2S","1S",//19
	"9P","8P","7P","6P","5P","4P","3P","2P","1P",//28
	"9M","8M","7M","6M","5M","4M","3M","2M","1M"//37
};
```

### 玩家存储

开一个结构体。考虑玩家有用的信息有哪些。

我得到的是：

1. 各手牌数量（手牌总数可以通过暴力计算得到）。
2. 玩家编号（可有可无）

代码如下（部分函数后面再实现）

```cpp
struct player
{
	int player_num;
	int card[50];
	inline char name()
	{
		return player_num+'A'-1;
	}
	void add(int num,bool st)//st 表示可否胡牌
	{
		cout<<name()<<" IN "<<num_to_card[num]<<'\n';
		card[num]++;
		if(st&&!(card[1])&&!(card[2])&&!(card[3]))//没有特殊牌
		{
			int tmp;
			copy_card(card,siz);
			if(!dis_to_do(tmp,4-(14-sum_card(card))/3))
			{
				cout<<name()<<" SELFDRAWN \n";
				cout<<name()<<" WIN";
				exit(0);
			}
		}
	}
	int push()//return num
	{
		int tmp=0;
		if(card[1])tmp=1;
		else if(card[2])tmp=2;
		else if(card[3])tmp=3;
//特殊牌
		else 
		{
			copy_card(card,siz);
			dis_to_do(tmp,4-(14-sum_card(siz))/3);
		}
		if(tmp!=1)cout<<name()<<" OUT "<<num_to_card[tmp]<<'\n';
		card[tmp]--;
		siz[tmp]--;
		return tmp;
	}
}players[5];
```

### 摸牌

将每一张牌直接读入，每次取出第一张。我无聊，所以用了 `queue`。

```cpp
queue<int> all_cards;

...
	for(int i=1;i<=148;i++)
	{
		cin>>ss;
		all_cards.push(card_to_num(ss));
	}
	for(int i=1;i<=13;i++)
	{
		for(int j=1;j<=4;j++)
		{
			players[j].add(all_cards.front(),0);
			all_cards.pop();
		}
	}
```

### 判断自摸或荣和

用后面的和牌距离算，距离为 `0` 时显然为荣和或自摸。

### 计算和牌距离

本题最难的部分。

考虑 `dp`。令 $dp(i,j,0/1,m,n)$ 表示考虑前 $i$ 张牌，已经有了 $j$ 个刻子或顺子，$0/1$ 个对子，计划凑成 $m$ 个形如 $(i-2,i-1,i)$ 的顺子，$m$ 个形如 $(i-1,i,i+1)$ 的顺子，此时的和牌距离。同时令 $dis(i,j,0/1,m,n)$ 为此时应该出的第一张牌。

显然有 $dp(3,0,0,0,0)=0$（我的是 $3$，因为编号不一样）。

这个时候，有三步：

1. 凑一个刻子。这在可能的剩余牌数 $\ge3$ 时才可行，如果有剩下的牌，跳到第三步。
2. 凑一个对子。同样的，这在可能的剩余牌数 $\ge2$ 是才可能，如果有剩下的牌，跳到第三步。
3. 凑一些顺子。此时只要考虑顺子数量 $\le2$ 即可（如果三个，那么凑三个刻子是等价的）

剩余牌数可以通过枚举得到，注意不能超过 $4-m-n$。

注意转移时不仅要转移步数，如果有更优的第一步牌也要转移。

部分细节在代码中标明。

代码：

```cpp
int dp[40][10][5][10][10];
int dis[40][10][5][10][10];
int siz[40];//记录每一个数字
inline void doit(int &st1,int &st2,int ne1,int ne2)
{
	if(st1>ne1||(st1==ne1&&st2>ne2))st1=ne1,st2=ne2;
}

int dis_to_do(int &first,int count)//first返回第一张牌，count传入需要几个副露，返回和牌距离
{
	memset(dp,0x3f,sizeof(dp));
	dp[3][0][0][0][0]=0;
	for(int i=3;i<=36;i++)
		for(int j=0;j<=count;j++)//需要的附露数 
			for(int k=0;k<=1;k++)
				for(int l=0;l<=2&&l+j<=count;l++)
				{
					for(int r=0;r<=2&&l+r+j<=count;r++)
					{
						if(dp[i][j][k][l][r]>20)continue;
//无效 （显然和牌距离比这个小）
						for(int x=l+r;x<=4;x++)
//最终有几张这样的牌
						{
							int nx=max(0,x-siz[i+1])+dp[i][j][k][l][r];
							int ny=((siz[i+1]>x&&dis[i][j][k][l][r]==0) ? (i+1) : dis[i][j][k][l][r]);
//如果这种牌最后的数量更少，那么显然要丢掉（一些）这种牌
//否则，不用丢这种牌，第一张出的与原来一致
							int now=x-l-r;
							if(now>=2&&(!k))
								doit(dp[i+1][j+l][1][r][now-2],dis[i+1][j+l][1][r][now-2],nx,ny);
//组了一对
							if(now>=3&&(j+l+r+1<=count))
								doit(dp[i+1][j+1+l][k][r][now-3],dis[i+1][j+1+l][k][r][now-3],nx,ny);
//组一个刻子
							if(now<=2)
//三个以上全当刻子就好了，同时得保证顺子合法 
								doit(dp[i+1][j+l][k][r][now],dis[i+1][j+l][k][r][now],nx,ny);
//全组了顺子
						}
						if(i<=10||i==19||i==28||i==37)break;
//每组的第一张牌不能组 
					}
					if(i<=10||i==19||i==28||i==37)break;
				}
	first=dis[37][count][1][0][0];
	return dp[37][count][1][0][0];
}
```

### 决定出的牌

优先下特殊牌，然后用计算和牌距离的函数计算即可。

### 碰，吃

同理，比较前后的和牌距离即可。注意有些吃是不合法的。

## 完整代码

```cpp
#include<bits/stdc++.h>

using namespace std;

const string num_to_card[]=
{
	"NULL","PASS","REVERSE","DOUBLE",//3
	"Z","F","B","N","W","S","E",//10
	"9S","8S","7S","6S","5S","4S","3S","2S","1S",//19
	"9P","8P","7P","6P","5P","4P","3P","2P","1P",//28
	"9M","8M","7M","6M","5M","4M","3M","2M","1M"//37
};

int card_to_num(string s)
{
	switch(s.length())
	{
		case 1:
			switch(s[0])
			{
				case 'Z':return 4;
				case 'F':return 5;
				case 'B':return 6;
				case 'N':return 7;
				case 'W':return 8;
				case 'S':return 9;
				case 'E':return 10;
				default:return 114514;
			}
		case 2:
			switch(s[1])
			{
				case 'S':return 20-(s[0]-'0');
				case 'P':return 29-(s[0]-'0');
				case 'M':return 38-(s[0]-'0');
				default:return 9824;
			}
		default:
			switch(s[0])
			{
				case 'P':return 1;
				case 'R':return 2;
				case 'D':return 3;
				default:return 998244353;
			}
	}
}

int dp[40][10][5][10][10];
int dis[40][10][5][10][10];
int siz[40];

inline int sum_card(int need[])
{
	int ans=0;
	for(int i=1;i<=37;i++)ans+=need[i];
	return ans;
}

inline void copy_card(int need[],int need2[])
{
	for(int i=1;i<=37;i++)
	{
		need2[i]=need[i];
	}
}

inline void doit(int &st1,int &st2,int ne1,int ne2)
{
	if(st1>ne1||(st1==ne1&&st2>ne2))st1=ne1,st2=ne2;
}

int dis_to_do(int &first,int count)
{
	//cout<<count<<"\n";
	memset(dp,0x3f,sizeof(dp));
	dp[3][0][0][0][0]=0;
	for(int i=3;i<=36;i++)
		for(int j=0;j<=count;j++)//需要的附露数 
			for(int k=0;k<=1;k++)
				for(int l=0;l<=2&&l+j<=count;l++)
				{
					for(int r=0;r<=2&&l+r+j<=count;r++)
					{
						if(dp[i][j][k][l][r]>20)continue;//无效 
						for(int x=l+r;x<=4;x++)
						{
							int nx=max(0,x-siz[i+1])+dp[i][j][k][l][r];
							int ny=((siz[i+1]>x&&dis[i][j][k][l][r]==0) ? (i+1) : dis[i][j][k][l][r]);
							int now=x-l-r;
							if(now>=2&&(!k))
								doit(dp[i+1][j+l][1][r][now-2],dis[i+1][j+l][1][r][now-2],nx,ny);//组了一对
							if(now>=3&&(j+l+r+1<=count))
								doit(dp[i+1][j+1+l][k][r][now-3],dis[i+1][j+1+l][k][r][now-3],nx,ny);//多一个杠
							if(now<=2)//三个以上全当杠就好了，得保证顺子合法 
								doit(dp[i+1][j+l][k][r][now],dis[i+1][j+l][k][r][now],nx,ny);//全组了顺子
						}
						if(i<=10||i==19||i==28||i==37)break;//每组的第一张牌不能组 
					}
					if(i<=10||i==19||i==28||i==37)break;
				}
	first=dis[37][count][1][0][0];
	return dp[37][count][1][0][0];
} 

queue<int> all_cards;

struct player
{
	int player_num;
	int card[50];
	inline char name()
	{
		return player_num+'A'-1;
	}
	void add(int num,bool st)
	{
		cout<<name()<<" IN "<<num_to_card[num]<<'\n';
		card[num]++;
		if(st&&!(card[1])&&!(card[2])&&!(card[3]))
		{
			int tmp;
			copy_card(card,siz);
			if(!dis_to_do(tmp,4-(14-sum_card(card))/3))
			{
				cout<<name()<<" SELFDRAWN \n";
				cout<<name()<<" WIN";
				exit(0);
			}
		}
	}
	int push()//return num
	{
		int tmp=0;
		if(card[1])tmp=1;
		else if(card[2])tmp=2;
		else if(card[3])tmp=3;
		else 
		{
			copy_card(card,siz);
			//for(int i=1;i<=37;i++)cout<<siz[i]<<' ';cout<<sum_card(siz)<<'\n';
			dis_to_do(tmp,4-(14-sum_card(siz))/3);
		}
		if(tmp!=1)cout<<name()<<" OUT "<<num_to_card[tmp]<<'\n';
		card[tmp]--;
		siz[tmp]--;
		return tmp;
	}
}players[5];

inline void next_player(int &now,bool flag)
{
	if(!flag)now=now%4+1;//norble
	else 
	{
		now--;
		if(!now)now=4;
	}
}

inline void print_cards(int now)//for debug
{
	cout<<players[now].name()<<" 's card: ";for(int i=1;i<=37;i++)for(int j=1;j<=players[now].card[i];j++)cout<<num_to_card[i]<<" ";cout<<"\n";
}

int main()
{
	//freopen("7147ans.txt","w",stdout);
	string ss;
	for(int i=1;i<=4;i++)players[i].player_num=i;
	for(int i=1;i<=148;i++)
	{
		cin>>ss;
		all_cards.push(card_to_num(ss));
	}
	for(int i=1;i<=13;i++)
	{
		for(int j=1;j<=4;j++)
		{
			players[j].add(all_cards.front(),0);
			all_cards.pop();
		}
	}
	int now=1;
	bool should_jmp=0;bool flag=0;
	for(;all_cards.size();)
	{
		//print_cards(now);
		int waste;
		if(should_jmp)goto after_touch;
		players[now].add(all_cards.front(),1);
		all_cards.pop();
		after_touch:;
		should_jmp=0;
		int tmp=players[now].push();
		if(tmp==1)
		{
			cout<<players[now].name()<<" OUT PASS ";
			next_player(now,flag);
			cout<<players[now].name()<<"\n";
			next_player(now,flag);
			continue;
		}
		else if(tmp==2)
		{
			flag^=1;
			next_player(now,flag);
			continue;
		}
		else if(tmp==3)continue;
		int now2=now;
		next_player(now2,flag);
		//胡牌
		for(int x=1;x<4;x++)
		{
			copy_card(players[now2].card,siz);
			siz[tmp]++;
			if(!dis_to_do(waste,4-(14-sum_card(siz))/3))
			{
				//print_cards(now2);
				cout<<players[now2].name()<<" RON\n";
				cout<<players[now2].name()<<" WIN\n";
				return 0;
			}
			next_player(now2,flag);
		} 
		now2=now;
		next_player(now2,flag);
		//碰 
		for(int x=1;x<4;x++)//自己不能碰自己
		{
			if(players[now2].card[tmp]>=2)
			{
				copy_card(players[now2].card,siz);
				int tt=dis_to_do(waste,4-(14-sum_card(siz))/3);
				siz[tmp]-=2;
				if(dis_to_do(waste,4-(14-sum_card(siz))/3)<tt)
				{
					cout<<players[now2].name()<<" PONG "<<num_to_card[tmp]<<' '<<num_to_card[tmp]<<' '<<num_to_card[tmp]<<'\n';
					now=now2;
					should_jmp=1;
					players[now2].card[tmp]-=2;
					break;
				}
			}
			next_player(now2,flag);
		}
		if(should_jmp)continue;
		if(tmp>10)
		{
			now2=now;next_player(now2,flag);
			//吃 
			for(int st=tmp-2;st<=tmp;st++)
			{
				copy_card(players[now2].card,siz);
				int ed=st+2;
				if(ed==11||ed==12||ed==20||ed==21||ed==29||ed==30)continue;
				int last=dis_to_do(waste,4-(14-sum_card(siz))/3);
				siz[st]--;siz[st+1]--;siz[st+2]--;siz[tmp]++;
				if(siz[st]<0||siz[ed]<0||siz[st+1]<0)continue;
				if(dis_to_do(waste,4-(14-sum_card(siz))/3)<last)
				{
					cout<<players[now2].name()<<" CHOW "<<num_to_card[ed]<<" "<<num_to_card[st+1]<<' '<<num_to_card[st]<<"\n";
					now=now2;
					should_jmp=1;
					players[now2].card[st]--;
					players[now2].card[ed]--;
					players[now2].card[st+1]--;
					players[now2].card[tmp]++;
					break;
				}
			}
		}
		if(should_jmp)continue;
		next_player(now,flag);
	}
	cout<<"DRAW";
	return 0;
}
```
