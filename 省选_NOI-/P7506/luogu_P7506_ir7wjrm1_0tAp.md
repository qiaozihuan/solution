题目链接：[P7506 「Wdsr-2.5」琪露诺的算数游戏](https://www.luogu.com.cn/problem/P7506)

------------

这是一道模拟题，我们不难从题目所给的信息中明确我们要模拟什么，但这题的重点不只是模拟（~~不然也不能评绿~~）而是考察我们的代码实现能力和细节处理能力。

那么我们重点放在细节处理这一块，首先 $p$ 的值会出现负数的情况，那么对于 $D_2$ 操作我们得稍微处理一下，避免在负数的情况下，无法取到正确的数，其次就是 $\tt{TURN}$ 操作，当我们顺时针进行操作时，第 $n$ 位玩家的下一位是第 $1$ 位玩家，逆时针进行操作时，第 $1$ 位玩家的下一位是第 $n$ 位玩家，还有几个小细节就是 $p$ 会在每一轮开始时初始化为 $0$,并且 $\tt{DOUBLE}$ 产生的影响仅当当前玩家进行完解除或一轮结束时解除，否则会传递给下一个玩家。那么当我们能正确处理以上细节时，这题也就迎刃而解了（前提是你码力得过关哦）

顺带提一句 map 用于处理这种题简直不要太好用，接下来我就放出了我 $200$ 多行的代码（~~屎~~）供大家参考参考（~~我知道别人50多行就打出来了~~ :  (   ）


------------
代码如下（~~切勿直接粘贴复制提交哦！！！~~）：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define rep(i,a,b) for(int i=(a);i<=(b);i++)
#define dwn(i,a,b) for(int i=(a);i>=(b);i--)
#define INF 0x3f3f3f3f
const int N=40;

int n,m,k;
map<int,vector<string>>player;
map<int,string>card;
map<string,int>the_val;
int now[6];
int start,the_way;
bool flg=0;

int get_idx1(int id,map<int,int> f){
    int f2=0,f3=0;
    rep(i,1,3){
        if(player[id][i][0]=='C'&&f[the_val[player[id][i]]])f2=i,f3=5;
        else if(player[id][i][0]=='A'&&f[the_val[player[id][i]]]&&f3<=4)f2=i,f3=4;
        else if(player[id][i][0]=='B'&&f[the_val[player[id][i]]]&&f3<=3)f2=i,f3=3;
        else if(player[id][i][0]=='D'&&f[the_val[player[id][i]]]&&f3<=2)f2=i,f3=2;
        else if(player[id][i][0]=='E'&&f[the_val[player[id][i]]]&&f3<=1)f2=i,f3=1;
    }
    return f2;
}
int get_idx2(int id,map<int,int>f){
    int f2=0,f3=0;
    rep(i,1,3){
        if(player[id][i][0]=='D'&&f[the_val[player[id][i]]])f2=i,f3=5;
        else if(player[id][i][0]=='B'&&f[the_val[player[id][i]]]&&f3<=4)f2=i,f3=4;
        else if(player[id][i][0]=='A'&&f[the_val[player[id][i]]]&&f3<=3)f2=i,f3=3;
        else if(player[id][i][0]=='C'&&f[the_val[player[id][i]]]&&f3<=2)f2=i,f3=2;
        else if(player[id][i][0]=='E'&&f[the_val[player[id][i]]]&&f3<=1)f2=i,f3=1;
    }
    return f2;
}
bool game_start(int id,int &p)
{
	map<int,int>f;
	memset(now,INF,sizeof now);
    flag:
    if(flg==0)//判断是否被施加DOUBLE效果
    {
		
        int a=the_val[player[id][1]],
		    b=the_val[player[id][2]],
			c=the_val[player[id][3]];
		now[1]=(a==21?p*2:(a==991)?99:(a==491)?49:(a==22)?((p<0&&p%2?-1:0)+p/2):(a==0)?0:p+a);
		now[2]=(b==21?p*2:(b==991)?99:(b==491)?49:(b==22)?((p<0&&p%2?-1:0)+p/2):(b==0)?0:p+b);
		now[3]=(c==21?p*2:(c==991)?99:(c==491)?49:(c==22)?((p<0&&p%2?-1:0)+p/2):(c==0)?0:p+c);
        
		int max_now=-INF;
        int which_card=0;
        
        
        rep(i,1,3)if(now[i]>=max_now&&now[i]<=99)max_now=now[i];
        rep(i,1,3)if(now[i]>=max_now&&now[i]<=99){
        	if(i==1&&a!=INF)f[a]=1;
        	else if(i==2&&b!=INF)f[b]=1;
        	else if(c!=INF)f[c]=1;
		}
        which_card=get_idx1(id,f);
        if(max_now==-INF){//打不出基本牌，只能看有无解牌
            int f1=0,f2=0,f3=0;
            rep(i,1,3)
            {
                if(player[id][i]=="PASS")f1=i;
                if(player[id][i]=="TURN")f2=i;
                if(player[id][i]=="DOUBLE")f3=i;
            }
            if(f1)which_card=f1;
            else if(f2)which_card=f2;
            else which_card=f3;
            if(which_card!=0)//有解牌可以用
            {
                cout<<player[id][0]
                <<" used "
                <<player[id][which_card]
                <<",now p="<<p<<"."<<endl;
                if(which_card==f2)the_way=!the_way;
                if(which_card==f3)flg=1;
                player[id][which_card]=card[k--];
                return false;
            }
            else{//无解牌，成为输家
                rep(i,1,3){
                    player[id][i]=card[k--];
                }
                start=id;
                cout<<player[id][0]<<" lost "<<"the game."<<endl;
                return true;
            }
        }
        else {//可以打出一张基本牌    
            p=max_now;
            cout<<player[id][0]
            <<" used "
            <<player[id][which_card]
            <<",now p="<<p<<"."<<endl; 
            player[id][which_card]=card[k--];
            return false;
        }
    }
    else{
        int f1=0,f2=0,f3=0;
        int which_card=0;
        rep(i,1,3)
        {
            if(player[id][i]=="PASS")f1=i;
            if(player[id][i]=="TURN")f2=i;
            if(player[id][i]=="DOUBLE")f3=i;
        }
        if(f1||f2||f3){//如果可以打出解牌
            if(f1)which_card=f1;
            else if(f2)which_card=f2;
            else which_card=f3;
            if(which_card==f2)the_way=!the_way;
            cout<<player[id][0]
            <<" used "
            <<player[id][which_card]
            <<",now p="<<p<<"."<<endl;
            player[id][which_card]=card[k--];
            return false;
        }
        else {
            int which_card=0;
            
            int a=the_val[player[id][1]],
		    b=the_val[player[id][2]],
			c=the_val[player[id][3]];
			now[1]=(a==21?p*2:(a==991)?99:(a==491)?49:(a==22)?((p<0&&p%2?-1:0)+p/2):(a==0)?0:p+a);
			now[2]=(b==21?p*2:(b==991)?99:(b==491)?49:(b==22)?((p<0&&p%2?-1:0)+p/2):(b==0)?0:p+b);
			now[3]=(c==21?p*2:(c==991)?99:(c==491)?49:(c==22)?((p<0&&p%2?-1:0)+p/2):(c==0)?0:p+c);
            
            int min_now=INF-1;
            rep(i,1,3)
            {
                if(now[i]<=min_now&&now[i]<=99){
                    min_now=now[i];
                }
            }
            rep(i,1,3)if(now[i]<=min_now&&min_now!=INF-1){
        		if(i==1&&a!=INF)f[a]=1;
        		else if(i==2&&b!=INF)f[b]=1;
        		else if(c!=INF)f[c]=1;
			}
            which_card=get_idx2(id,f);
            if(min_now==INF-1){
                rep(i,1,3){
                    player[id][i]=card[k--];
                }
                start=id;
                cout<<player[id][0]<<" lost "<<"the game."<<endl;
                return true;
            }
            else{
                p=min_now;
                cout<<player[id][0]
                    <<" used "
                    <<player[id][which_card]
                    <<",now p="<<p<<"."<<endl;
                player[id][which_card]=card[k--];
                flg=0;
                f.clear();
                goto flag;
            }
        }
    }
}

int main()
{
	//freopen("P7506_13.in","r",stdin);
    scanf("%d%d%d",&n,&m,&k);
    the_val["A1"]=1,the_val["A2"]=2,the_val["A5"]=5;
    the_val["A9"]=9,the_val["A19"]=19,the_val["A49"]=49;
    the_val["A99"]=99,the_val["B1"]=-1,the_val["B9"]=-9;
    the_val["B19"]=-19,the_val["C2"]=21,the_val["D2"]=22;
    the_val["E0"]=0,the_val["E49"]=491,the_val["E99"]=991;
    the_val["DOUBLE"]=INF,the_val["PASS"]=INF,the_val["TURN"]=INF;
    rep(i,1,n)
    {
        string name,c1,c2,c3;
        cin>>name>>c1>>c2>>c3;
        player[i]={name,c1,c2,c3};
    }
    dwn(i,k,1)
    {
        string c;cin>>c;
        card[i]=c;
    }
    start=1;
    the_way=1;
    int now_cnt=1;
    while(now_cnt<=m)
    {
        int p=0;
        cout<<"Round "<<now_cnt<<":"<<endl;
        while(!game_start(start,p)){
        	if(the_way==1) 
        	{
        		start+=1;
        		if(start>n)start=1;
			}
			else {
				start-=1;
				if(start<1)start=n;
			}
		}
		the_way=1;
		flg=0;
        now_cnt++;
    }
}
```
