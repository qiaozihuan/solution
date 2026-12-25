### 前言：
~~作为一名 $5$ 段棋手，切这道题还是花了几个小时，最后发现愚型的气多算了一口，而且没有用对应的方法将其减掉，所以不管是围棋还是 OI 都还是太菜了！~~

祭 [P1039 [NOIP2003 提高组] 侦探推理](https://www.luogu.com.cn/problem/P1039)，[P9169 [省选联考 2023] 过河卒](https://www.luogu.com.cn/problem/P9169)，[P4008 [NOI2003] 文本编辑器](https://www.luogu.com.cn/problem/P4008)，[P4567 [AHOI2006] 文本编辑器](https://www.luogu.com.cn/problem/P4567) 后的第五道大模拟！

### 思路：
可以发现，一块棋中的每个棋子都共用整块棋的气。那么可以把每一块棋看成一个连通块，用并查集维护连通性以及气就可以了。

黑白走棋时，只要一直向后枚举棋子，直到有一个位置能走了为止。如果都不能，就输出 `-1 -1` 结束程序。
### 细节：

#### 气：
注意到围棋中 **气** 的定义是：与棋子直线相邻空的交叉点。按照围棋里的算法，下图的这种愚型只算 $7$ 口气（分别是 $(19,B),(19,C),(18,A),(18,D),(17,B),(17,D),(16,C)$）。

![](https://cdn.luogu.com.cn/upload/image_hosting/wzmjwrro.png)

可以发现，如果我们按照一块棋中每个棋子的气之和来算整块棋的气，就会重复计算 $(17,B)$ 这个点，这块棋的气就会被算为 $8$ 口。

我们可以每次合并的时候特判这种情况，但是这样处理起来就比较麻烦。

~~由于这是 OI，~~ 我们可以重新定义 **气** 为：一块棋中每个棋子的气之和。由于我们并不关心一块棋的气具体是几，而是关心是否活着（即气是否不为 $0$），只要每次操作抵消掉重新定义带来的影响就好了。具体地，添加一个棋子，在计算周围的对方的棋子的气时，只要每个都减就好了，并不需要考虑是否是同一个连通块的棋子。这样刚好能抵消掉愚型多算的气。

下完一手棋，计算周围棋子的气：
```cpp
void xia(ll x,ll y,bool col){
    for(int k=0;k<4;k++){
        ll px=x+dx[k],py=y+dy[k];
        if(check(px,py))
            if(go[px][py]==col) qi[getfa(P(px,py))]--,hb(P(x,y),P(px,py));
            //和旁边的自己的棋子合并（注意会少一口气）
            else if(go[px][py]==!col) qi[getfa(P(px,py))]--;
            //旁边的对方的棋子会少一口气
            else if(!~go[px][py]) qi[getfa(P(x,y))]++;//如果是空地，这个子（即连通块）加一口气
    }
}
```

#### 判断是否可以落子：
首先不能下在棋子上面。

我们先判断会不会吃掉对方。具体方法：给四周的对方棋子气减去 $1$，判断是否都 $>0$。注意这里一块棋都不能死，所以只要有一块 $\le 0$ 就不行。

判断是否会吃掉对方的棋子：
```cpp
bool tries(ll x,ll y,bool col,ll t){
    //判断对手棋子会不会死（判断放上这颗棋子后，旁边的对手棋子的气是否都 >0）
	for(int k=0;k<4;k++){
		ll px=x+dx[k],py=y+dy[k];
		if(check(px,py))
			if(go[px][py]==col) qi[getfa(P(px,py))]-=t;
	}
	for(int k=0;k<4;k++){
		ll px=x+dx[k],py=y+dy[k];
		if(check(px,py))
			if(go[px][py]==col&&qi[getfa(P(px,py))]<=0) return 0;
	}
	return 1;
}
```
然后我们要判断自己会不会死。

考虑放上棋子后，四周自己的棋子会形成一个连通块，而周围棋子的气都会 $-1$，要求整个连通块的气 $>0$。

具体方法：只要有一块（或者要放上的子）的气 $\ge 1$ 就行了。

判断自己是否会死：
```cpp
bool trie2(ll x,ll y,bool col,ll t){
    //判断自己棋子会不会死（判断放上这颗棋子后，旁边的同色棋子的气是否有至少一个 >0）
	for(int k=0;k<4;k++){
		ll px=x+dx[k],py=y+dy[k];
		if(check(px,py))
			if(go[px][py]==col) qi[getfa(P(px,py))]-=t;
	}
	for(int k=0;k<4;k++){
		ll px=x+dx[k],py=y+dy[k];
		if(check(px,py))
			if(go[px][py]==col&&qi[getfa(P(px,py))]>0) return 1;
	}
	return 0;
}
```
合并上面两个步骤就可以判断这个位置是不是可以下了。

判断能否下：
```cpp
bool ok(ll x,ll y,bool col){
    if(~go[x][y]) return 0;//必须下在空地上
    bool t=tries(x,y,!col,1);//检查会不会吃掉对方的棋子
    tries(x,y,!col,-1);//回退
    if(!t) return 0;
    //检查是不是禁手（下了之后自己会不会死）
    for(int k=0;k<4;k++){
        ll px=x+dx[k],py=y+dy[k];
        if(check(px,py))
            if(!~go[px][py]) return 1;//如果这颗子本身有气，就不会死
    }
    t=trie2(x,y,col,1);trie2(x,y,col,-1);
    return t;
}
```

### 完整代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll N=666;
ll n,x=1,y=1,xx=1,yy=1,qi[N*N],fa[N*N],go[N][N];
ll dx[]={-1,0,0,1},dy[]={0,-1,1,0};
string s;
ll P(ll x,ll y){return (x-1)*n+y;}//压维
ll getfa(ll x){return fa[x]==x?x:fa[x]=getfa(fa[x]);}
void hb(ll x,ll y){
    x=getfa(x),y=getfa(y);
    if(x==y) return;
    qi[y]+=qi[x],fa[x]=y;//加上气
}
void init(){for(int i=1;i<=n*n;i++) fa[i]=i;}
bool check(ll x,ll y){return 1<=x&&x<=n&&1<=y&&y<=n;}
bool tries(ll x,ll y,bool col,ll t){
    //判断对手棋子会不会死（判断放上这颗棋子后，旁边的对手棋子的气是否都 >0）
	for(int k=0;k<4;k++){
		ll px=x+dx[k],py=y+dy[k];
		if(check(px,py))
			if(go[px][py]==col) qi[getfa(P(px,py))]-=t;
	}
	for(int k=0;k<4;k++){
		ll px=x+dx[k],py=y+dy[k];
		if(check(px,py))
			if(go[px][py]==col&&qi[getfa(P(px,py))]<=0) return 0;
	}
	return 1;
}
bool trie2(ll x,ll y,bool col,ll t){
    //判断自己棋子会不会死（判断放上这颗棋子后，旁边的同色棋子的气是否有至少一个 >0）
	for(int k=0;k<4;k++){
		ll px=x+dx[k],py=y+dy[k];
		if(check(px,py))
			if(go[px][py]==col) qi[getfa(P(px,py))]-=t;
	}
	for(int k=0;k<4;k++){
		ll px=x+dx[k],py=y+dy[k];
		if(check(px,py))
			if(go[px][py]==col&&qi[getfa(P(px,py))]>0) return 1;
	}
	return 0;
}
bool ok(ll x,ll y,bool col){
    if(~go[x][y]) return 0;//必须下在空地上
    bool t=tries(x,y,!col,1);//检查会不会吃掉对方的棋子
    tries(x,y,!col,-1);//回退
    if(!t) return 0;
    //检查是不是禁手（下了之后自己会不会死）
    for(int k=0;k<4;k++){
        ll px=x+dx[k],py=y+dy[k];
        if(check(px,py))
            if(!~go[px][py]) return 1;//如果这颗子本身有气，就不会死
    }
    t=trie2(x,y,col,1);trie2(x,y,col,-1);
    return t;
}
void xia(ll x,ll y,bool col){
    for(int k=0;k<4;k++){
        ll px=x+dx[k],py=y+dy[k];
        if(check(px,py))
            if(go[px][py]==col) qi[getfa(P(px,py))]--,hb(P(x,y),P(px,py));
            //和旁边的自己的棋子合并（注意会少一口气）
            else if(go[px][py]==!col) qi[getfa(P(px,py))]--;
            //旁边的对方的棋子会少一口气
            else if(!~go[px][py]) qi[getfa(P(x,y))]++;//如果是空地，这个子（即连通块）加一口气
    }
}
int main(){
    ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
    cin>>n;init();
    for(int i=1;i<=n;i++){
        cin>>s;s=" "+s;
        for(int j=1;j<=n;j++) go[i][j]=(s[j]=='.'?-1:(s[j]=='X'?1:0));
        //1 表示黑棋，0 表示白棋，-1 表示空地
    }
    for(int i=1;i<=n;i++)
        for(int j=1;j<=n;j++)
        	if(~go[i][j])//只计算黑/白棋的气
	            for(int k=0;k<4;k++){
	                ll px=i+dx[k],py=j+dy[k];
	                if(check(px,py))//向四周拓展
	                    if(!~go[px][py]) qi[getfa(P(i,j))]++;//多一口气
	                    else if(go[px][py]==go[i][j]) hb(P(i,j),P(px,py));//合并成一个连通块
	            }
    while(1){
        //找到黑棋能下的第一个点
        while(x<=n&&!ok(x,y,1)) if(y==n) x++,y=1;else y++;
        if(x>n) break;//找不到
        cout<<x<<" "<<y<<"\n";go[x][y]=1;xia(x,y,1);
        while(xx<=n&&!ok(xx,yy,0)) if(yy==n) xx++,yy=1;else yy++;
        if(xx>n) break;
        cout<<xx<<" "<<yy<<"\n";go[xx][yy]=0;xia(xx,yy,0);
    }
    cout<<"-1 -1";
    return 0;
}
```
### 后记：
作为一名围棋界的业余退役选手，对围棋的感触还是挺深的。

思维的火花在棋盘间碰撞，变幻莫测的形势使我深深地爱上了他。

![](https://cdn.luogu.com.cn/upload/image_hosting/c3erezvb.png)

可我被迫离开了他，唯一陪伴我至今的爱好只剩 OI。

我也曾想过人生的意义是什么却没有结果，而如今，围棋与 OI 告诉我，人生的意义是热爱。两年后我终将会 AFO，但就像围棋一样永远藏在我的网名“见合”中，永远陪伴着我。
