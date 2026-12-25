肥肠简单的一道题目？

题目让我们实现 5 个操作。

**注意**下标从 0 开始。

### 第一个操作：`ICE_BARRAGE R C D S`

琪露诺站在 $R$ 行 $C$ 列向方向 $D$ 发射弹幕，使该方向距离不超 $S$ 的格子冷冻度 $+1$，冰冻度不超过 $4$。注意点大概就是飞出地图直接停止不要越界查询数组。

简单模拟即可。

### 第二个操作：`MAKE_ICE_BLOCK`

琪露诺把地图上所有冰冻度为 $4$ 的格子冰冻度清零，获得对应数量的冰砖。

简单模拟，遍历地图即可。没什么注意点。

### 第三个操作：`PUT_ICE_BLOCK R C H`

把一块冰砖放到 $R$ 行 $C$ 列 $H$ 高的位置。

条件这些的题目有了，就是下面几种情况：
1. 没有冰砖。
2. 冰砖在半空没有依附，或该位置有冰砖，依附是上下左右前后有冰砖或在地上。（我写的时候还在思考上面有冰砖可不可以）
3. 冰砖在房子外。代入题面的式子即可。
4. 冰砖在房子内。同上。
5. 冰砖放在了墙的位置。只要不满足上面的条件，那么这个自然是满足的。

**注意**：冰砖如果放在地上，要清空这个位置的冰冻度。

### 第四个操作：`REMOVE_ICE_BLOCK R C H`

取走 $R$ 行 $C$ 列 $H$ 高的冰砖。

可能取走冰砖后，会出现冰砖没有依靠然后摔碎。我选择用 dfs 从每一个地面上的冰砖开始，遍历冰砖的连通块。有冰砖但没遍历到的就是悬空冰砖会摔碎。

---

恭喜你已经把前四个操作写完了，准备好迎接大🐕💩了吗？

## 第五个操作：`MAKE_ROOF`

这个操作可以分成几部分来写：
1. 建造屋顶。
2. 移除多余冰砖。
3. 补墙。
4. 剩下的。~~这个名字可能不是很好但我编不下去了。~~

### 建造屋顶
遍历所有是墙的位置，记录冰砖的最高高度，有一个很方便的方法是把操作三的判断内外条件复制下来。

屋顶的高度就是墙上最高冰砖的高度 $+1$。

>如果之前错误放置在房子内部的冰砖恰好充当了屋顶的一部分，那么就不用在这个位置再放冰砖了。

所以要枚举所有该放屋顶的位置，只记录没有冰砖的位置。

题面还有：
>注意，放屋顶的时候可能会触及到高度为 $H_M$ 的那个平面。

要判断冰砖够不够。内部空间的问题，只用判断 $3\le H_X$，$3\le H_Y$ 和高度就行了。

### 移除多余冰砖
判断冰砖是否在房屋内外即可，套用操作三的等式，**注意**建造屋顶后比屋顶高的也是外面。

移除多余冰砖后，可能有悬空冰砖，用类似操作四的方法处理即可，**注意**屋顶悬空的情况。多余的和悬空的冰砖会被回收而不是碎掉。

### 补墙

>使用尽可能少的冰砖，在正确的位置填补墙壁，使房屋的状态不满足墙壁有残缺的定义。

题面里提到了：
>**大多数**情况我们无需考虑四角的柱子是否完整。

所以显然还是有[特殊情况](https://www.luogu.com.cn/discuss/432365)的。

这个也不难处理，枚举留门的位置，计算需要的的冰砖数量即可，再加上上面的特殊情况。

还有一[点](https://www.luogu.com.cn/discuss/1088073)。对于下面那个图的情况，如果在两个位置开门需要的冰砖数量一样，选择门被堵得少的那个即可处理这种情况。

### 剩下的

首先留门的位置就是补墙时枚举出来的位置。把堵门的砖扣掉也会回收。

输出是否有残缺，判断补墙所用的冰砖数量即可。

四角的柱子，**注意**如果你开门开在角落，在补墙时已经把柱子补了一部分，不要重复算。

最后 `CIRNO IS PERFECT!` 的部分。大部分的条件都可以用上面的信息得到。**注意**，他说的是：
>房子四角的柱子也在**造屋顶**前完全造好，

所以如果你门开在角落，你补的柱子是不算的，只需要在补墙前算就行了。

门恰好开在了某面墙的正中央的情况，首先前提条件是没有残缺，所以不会有多个门的候选位置，判断一下即可。

然后恭喜你已经做出这道大🐕💩题目了。

:::success[code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define un unsigned
using namespace std;
const int maxn=25;
int freeze[maxn][maxn],icenum,n,Hm,HR,HX,HC,HY;
bool iswall[maxn][maxn][maxn],perfect=1;
void ICE_BARRAGE(int R,int C,int D,int S)
{
	S++;
	int ans=0;
	while(S)
	{
		if(R>=0 && C>=0 && R<n && C<n)
		{
			if(iswall[R][C][0])break;
			if(freeze[R][C]<4)freeze[R][C]++,ans++;
		}
		S--;
		if(D==0)R--;
		if(D==1)R--,C--;
		if(D==2)C--;
		if(D==3)R++,C--;
		if(D==4)R++;
		if(D==5)R++,C++;
		if(D==6)C++;
		if(D==7)R--,C++;
	}
	cout<<"CIRNO FREEZED "<<ans<<" BLOCK(S)\n";
}
void MAKE_ICE_BLOCK()
{
	int ans=0;
	for(int x=0;x<n;x++)
	{
		for(int y=0;y<n;y++)
		{
			if(freeze[x][y]==4)freeze[x][y]=0,ans++;
		}
	}
	icenum+=ans;
	cout<<"CIRNO MADE "<<ans<<" ICE BLOCK(S),NOW SHE HAS "<<icenum<<" ICE BLOCK(S)\n";
}
void PUT_ICE_BLOCK(int R,int C,int H)
{
	if(icenum==0)
	{
		cout<<"CIRNO HAS NO ICE_BLOCK\n";
		return;
	}
	if(iswall[R][C][H])
	{
		cout<<"BAKA CIRNO,CAN'T PUT HERE\n";
		return;
	}
	if(H && (!R || !iswall[R-1][C][H]) && (!C || !iswall[R][C-1][H]) && !iswall[R+1][C][H] && 
	!iswall[R][C+1][H] && !iswall[R][C][H-1] && !iswall[R][C][H+1])
	{
		cout<<"BAKA CIRNO,CAN'T PUT HERE\n";
		return;
	}
	if(R<HR || R>HR+HX-1 || C<HC || C>HC+HY-1)
	{
		cout<<"CIRNO MISSED THE PLACE\n";
		iswall[R][C][H]=1;
		if(!H)freeze[R][C]=0;
		icenum--;
		return;
	}
	if(HR+1<=R && R<=HR+HX-2 && HC+1<=C && C<=HC+HY-2)
	{
		cout<<"CIRNO PUT AN ICE_BLOCK INSIDE THE HOUSE\n";
		iswall[R][C][H]=1;
		if(!H)freeze[R][C]=0;
		icenum--;
		return;
	}
	iswall[R][C][H]=1;
	if(!H)freeze[R][C]=0;
	icenum--;
	cout<<"CIRNO SUCCESSFULLY PUT AN ICE_BLOCK,NOW SHE HAS "<<icenum<<" ICE_BLOCK(S)\n";
}
bool vis[maxn][maxn][maxn];
void dfs(int x,int y,int h)
{
	if(!iswall[x][y][h])return;
	if(vis[x][y][h])return;
	vis[x][y][h]=1;
	if(x)dfs(x-1,y,h);
	if(y)dfs(x,y-1,h);
	if(h)dfs(x,y,h-1);
	dfs(x+1,y,h);
	dfs(x,y+1,h);
	dfs(x,y,h+1);
}
void REMOVE_ICE_BLOCK(int R,int C,int H)
{
	if(!iswall[R][C][H])
	{
		cout<<"BAKA CIRNO,THERE IS NO ICE_BLOCK\n";
		return;
	}
	iswall[R][C][H]=0;
	icenum++;
	for(int x=0;x<n;x++)
		for(int y=0;y<n;y++)
			for(int h=0;h<Hm;h++)vis[x][y][h]=0;
	for(int x=0;x<n;x++)
		for(int y=0;y<n;y++)dfs(x,y,0);
	int ans=0;
	for(int x=0;x<n;x++)
		for(int y=0;y<n;y++)
			for(int h=0;h<Hm;h++)if(!vis[x][y][h] && iswall[x][y][h])ans++,iswall[x][y][h]=0;
	if(ans)
	{
		cout<<"CIRNO REMOVED AN ICE_BLOCK,AND "<<ans<<" BLOCK(S) ARE BROKEN\n";
		return;
	}
	cout<<"CIRNO REMOVED AN ICE_BLOCK\n";
}

bool needwall[maxn][maxn][maxn],isdoor[maxn][maxn][maxn];
int checkdoor(int R,int C)
{
	isdoor[R][C][0]=isdoor[R][C][1]=1;
	int need=0;
	for(int x=0;x<n;x++)
		for(int y=0;y<n;y++)
			for(int h=0;h<Hm;h++)if(!iswall[x][y][h] && needwall[x][y][h] && !isdoor[x][y][h])need++;
	int Need=need;
	need=0;
	if(R==HR+1)
	{
		if(!iswall[R][C][0] && !iswall[R-1][C][0])need++;
		if(!iswall[R][C][1] && !iswall[R-1][C][1])need++;
	}
	if(R==HR+HX-2)
	{
		if(!iswall[R][C][0] && !iswall[R+1][C][0])need++;
		if(!iswall[R][C][1] && !iswall[R+1][C][1])need++;
	}
	if(C==HC+1)
	{
		if(!iswall[R][C][0] && !iswall[R][C-1][0])need++;
		if(!iswall[R][C][1] && !iswall[R][C-1][1])need++;
	}
	if(C==HC+HY-2)
	{
		if(!iswall[R][C][0] && !iswall[R][C+1][0])need++;
		if(!iswall[R][C][1] && !iswall[R][C+1][1])need++;
	}
	isdoor[R][C][0]=isdoor[R][C][1]=0;
	return need+Need;
}
void MAKE_ROOF()
{
	int H=-1;
	for(int x=0;x<n;x++)
		for(int y=0;y<n;y++)
			for(int h=0;h<Hm;h++)
			{
				int R=x,C=y;
				if(!iswall[x][y][h])continue;
				if(R<HR || R>HR+HX-1 || C<HC || C>HC+HY-1)continue;
				if(HR+1<=R && R<=HR+HX-2 && HC+1<=C && C<=HC+HY-2)continue;
				H=max(H,h);
			}
	int ans=0;
	for(int x=HR;x<=HR+HX-1;x++)
		for(int y=HC;y<=HC+HY-1;y++)
		{
			if(!iswall[x][y][H+1])ans++,iswall[x][y][H+1]=1;
		}
	if(ans>icenum)
	{
		cout<<"SORRY CIRNO,NOT ENOUGH ICE_BLOCK(S) TO MAKE ROOF\n";
		return;
	}
	if(H<1 || HX<=2 || HY<=2)
	{
		cout<<"SORRY CIRNO,HOUSE IS TOO SMALL\n";
		return;
	}
	icenum-=ans;
	int K1=0,K2=0;
	for(int x=0;x<n;x++)
		for(int y=0;y<n;y++)
			for(int h=0;h<=Hm;h++)
			{
				int R=x,C=y;
				if(!iswall[x][y][h])continue;
				if(h>H+1)
				{
					K2++,iswall[x][y][h]=0;
					continue;
				}
				if(R<HR || R>HR+HX-1 || C<HC || C>HC+HY-1)K2++,iswall[x][y][h]=0;
				if(HR+1<=R && R<=HR+HX-2 && HC+1<=C && C<=HC+HY-2 && h<=H)K1++,iswall[x][y][h]=0;
			}
	cout<<K1<<" ICE_BLOCK(S) INSIDE THE HOUSE NEED TO BE REMOVED\n"<<K2<<" ICE_BLOCK(S) OUTSIDE THE HOUSE NEED TO BE REMOVED\n";
	icenum+=K1+K2;
	if(K1||K2)perfect=0;
	for(int x=0;x<n;x++)
		for(int y=0;y<n;y++)
			for(int h=0;h<=Hm;h++)vis[x][y][h]=0;
	for(int x=0;x<n;x++)
		for(int y=0;y<n;y++)dfs(x,y,0);
	bool yep=0;
	for(int x=HR;x<=HR+HX-1;x++)
		for(int y=HC;y<=HC+HY-1;y++)
			if(!vis[x][y][H+1])yep=1; 
	if(yep)
	{
		cout<<"SORRY CIRNO,HOUSE IS BROKEN WHEN REMOVING BLOCKS\n";
		return;
	}
	for(int x=0;x<n;x++)
		for(int y=0;y<n;y++)
			for(int h=0;h<=Hm;h++)if(!vis[x][y][h] && iswall[x][y][h])iswall[x][y][h]=0,icenum++;
	bool yepdoor=0;
	int miuse=1e9,wx,wy;
	for(int x=HR+1;x<HR+HX-1;x++)for(int h=0;h<=H;h++)needwall[x][HC][h]=needwall[x][HC+HY-1][h]=1;
	for(int y=HC+1;y<HC+HY-1;y++)for(int h=0;h<=H;h++)needwall[HR][y][h]=needwall[HR+HX-1][y][h]=1; 
	for(int x=HR+1;x<HR+HX-1;x++)
	{
		int use=checkdoor(x,HC);
		if(use==miuse)if(iswall[x][HC][0]+iswall[x][HC][1]<iswall[wx][wy][0]+iswall[wx][wy][1])wx=x,wy=HC;
		if(use<miuse)miuse=use,wx=x,wy=HC;
		use=checkdoor(x,HC+HY-1);
		if(use==miuse)if(iswall[x][HC+HY-1][0]+iswall[x][HC+HY-1][1]<iswall[wx][wy][0]+iswall[wx][wy][1])wx=x,wy=HC+HY-1;
		if(use<miuse)miuse=use,wx=x,wy=HC+HY-1;
	}
	for(int y=HC+1;y<HC+HY-1;y++)
	{
		int use=checkdoor(HR,y);
		if(use==miuse)if(iswall[HR][y][0]+iswall[HR][y][1]<iswall[wx][wy][0]+iswall[wx][wy][1])wx=HR,wy=y;
		if(use<miuse)miuse=use,wx=HR,wy=y;
		use=checkdoor(HR+HX-1,y);
		if(use==miuse)if(iswall[HR+HX-1][y][0]+iswall[HR+HX-1][y][1]<iswall[wx][wy][0]+iswall[wx][wy][1])wx=HR+HX-1,wy=y;
		if(use<miuse)miuse=use,wx=HR+HX-1,wy=y;
	}
	if(icenum<miuse)
	{
		cout<<"SORRY CIRNO,NOT ENOUGH ICE_BLOCKS TO FIX THE WALL\n";
		return;
	}
	for(int x=0;x<n;x++)
		for(int y=0;y<n;y++)
			for(int h=0;h<Hm;h++)
			{
				if(!needwall[x][y][h] || iswall[x][y][h])continue;
				if(x==wx && y==wy && h<2)continue;
				iswall[x][y][h]=1;
				icenum--;
			}
	if(wx==HR+1)
	{
		if(!iswall[wx][wy][0] && !iswall[wx-1][wy][0])icenum--,iswall[wx-1][wy][0]=1;
		if(!iswall[wx][wy][1] && !iswall[wx-1][wy][1])icenum--,iswall[wx-1][wy][1]=1;
	}
	if(wx==HR+HX-2)
	{
		if(!iswall[wx][wy][0] && !iswall[wx+1][wy][0])icenum--,iswall[wx+1][wy][0]=1;
		if(!iswall[wx][wy][1] && !iswall[wx+1][wy][1])icenum--,iswall[wx+1][wy][1]=1;
	}
	if(wy==HC+1)
	{
		if(!iswall[wx][wy][0] && !iswall[wx][wy-1][0])icenum--,iswall[wx][wy-1][0]=1;
		if(!iswall[wx][wy][1] && !iswall[wx][wy-1][1])icenum--,iswall[wx][wy-1][1]=1;
	}
	if(wy==HC+HY-2)
	{
		if(!iswall[wx][wy][0] && !iswall[wx][wy+1][0])icenum--,iswall[wx][wy+1][0]=1;
		if(!iswall[wx][wy][1] && !iswall[wx][wy+1][1])icenum--,iswall[wx][wy+1][1]=1;
	}
//	cout<<wx<<' '<<wy<<'\n';
//	for(int h=0;h<Hm;h++)
//	{
//		for(int x=0;x<n;x++,cout<<'\n')for(int y=0;y<n;y++)if(iswall[x][y][h])cout<<'#';else cout<<'.';
//		cout<<'\n';
//	}
	cout<<"GOOD JOB CIRNO,SUCCESSFULLY BUILT THE HOUSE\n";
	if(!iswall[wx][wy][0] && !iswall[wx][wy][1])
	{
		cout<<"DOOR IS OK\n";
	}
	else 
	{
		cout<<"HOUSE HAS NO DOOR\n";
		perfect=0;
		if(iswall[wx][wy][0])iswall[wx][wy][0]=0,icenum++;
		if(iswall[wx][wy][1])iswall[wx][wy][1]=0,icenum++;
	}
	if(miuse)
	{
		cout<<"WALL NEED TO BE FIXED\n";
		perfect=0;
	}
	else cout<<"WALL IS OK\n";
	int corner=0;
	for(int h=0;h<=H;h++)
	{
		if(!iswall[HR][HC][h])corner++;
		if(!iswall[HR+HX-1][HC][h])corner++;
		if(!iswall[HR][HC+HY-1][h])corner++;
		if(!iswall[HR+HX-1][HC+HY-1][h])corner++;
	}
	if(corner)
	{
		cout<<"CORNER NEED TO BE FIXED\n";
		icenum=max(0ll,icenum-corner);
		perfect=0;
	}
	else cout<<"CORNER IS OK\n";
	cout<<"CIRNO FINALLY HAS "<<icenum<<" ICE_BLOCK(S)\n";
	if(perfect)
	{
		perfect=0;
		if(wx==HR || wx==HR+HX-1)
		{
			if(HY&1)
			{
				if(HC+(HY+1)/2-1==wy)perfect=1;
			}
			else if(HC+HY/2-1==wy || HC+HY/2==wy)perfect=1;
		}
		if(wy==HC || wy==HC+HY-1)
		{
			if(HX&1)
			{
				if(HR+(HX+1)/2-1==wx)perfect=1;
			}
			else if(HR+HX/2-1==wx || HR+HX/2==wx)perfect=1;
		}
		if(perfect)cout<<"CIRNO IS PERFECT!"; 
	}
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	cin>>Hm;
	cin>>HR>>HC>>HX>>HY;
	int T;
	cin>>T;
	while(T--)
	{
		string op;
		cin>>op;
		if(op=="ICE_BARRAGE")
		{
			int R,C,D,S;
			cin>>R>>C>>D>>S;
			ICE_BARRAGE(R,C,D,S);
		}
		if(op=="MAKE_ICE_BLOCK")
		{
			MAKE_ICE_BLOCK();
		}
		if(op=="PUT_ICE_BLOCK")
		{
			int R,C,H;
			cin>>R>>C>>H;
			PUT_ICE_BLOCK(R,C,H);
		}
		if(op=="REMOVE_ICE_BLOCK")
		{
			int R,C,H;
			cin>>R>>C>>H;
			REMOVE_ICE_BLOCK(R,C,H);
		}
		if(op=="MAKE_ROOF")
		{
			MAKE_ROOF();
		}
	}
	return 0;
}
/*
*/
```

:::
