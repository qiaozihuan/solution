看不少神仙都做了很久，不太懂，从 2023-10-18 15:20 开始写到 20:50 就过了，中间还有大概 1h 的吃饭时间，感觉其实没那么难。

首先是一些前置函数和变量：

```cpp
int dir[4][2]={{0,1},{1,0},{0,-1},{-1,0}};//四个方向的 xy 分量
int n,m,k,q;
int nt;// 当前是第几个有效操作
int a[505][505],b[505][505],c[505][505],d[505][505];// a 和 b 同输入，c 表示是否被消掉，d 是临时数组
int mcol[10005][5];// 每个有效操作的主要颜色
int ans1,ans2,ans3,ans4,ans5;// 五种答案
int cursum,rounds;// 当前颜色和以及当前是一个操作的第几轮
int x,y,xx,yy;// 交换的两个位置
int useful=1;// 是否全都有效
bool ok(int x,int y){return x>=1&&x<=n&&y>=1&&y<=m;}// 位置是否在地图内
```

首先是对于每个操作，都要进行以下步骤：

1. 判断是否合法
2. 直接交换
3. 进行若干轮操作
4. 检查连锁奖分
5. 计算牌型奖分

对于判断，可以直接写一个函数检查是否存在横或竖的三个连着的同色。

```cpp
bool check(){
	for(int i=1;i<=n;i++)for(int j=1;j<=m;j++){
		if(ok(i-1,j)&&ok(i+1,j)&&a[i-1][j]==a[i][j]&&a[i][j]==a[i+1][j]&&a[i][j])return 1;
		if(ok(i,j-1)&&ok(i,j+1)&&a[i][j-1]==a[i][j]&&a[i][j]==a[i][j+1]&&a[i][j])return 1;
	}
	return 0;
}
```

对于若干轮操作，我们可以有这样一个过程：

```cpp
for(rounds=1;check();++rounds){
	cursum=0;
	Do_A_Round(rounds==1);// 完成一轮，参数表示是否为第一次（第一次需要找出主颜色）
	down();// 下落
	ans1+=cursum*rounds;// 计算消除奖分
}
```

`down()` 比较容易实现，这里就主要看如何进行一轮操作。

每一轮操作都要做以下事：

1. 找到所有刚交换就可以消掉的位置
2. 如果是第一轮计算主颜色
3. 把所有可以消掉的连通块全都计算到组合奖分（注意这里可能因为下落导致出现非常多，要计算每个连通块）
4. 每次把当前的所有被消掉的方块都检查一遍特殊效果

```cpp
void Do_A_Round(bool first){
	addtg();// 和 check 类似，就是把检查到的位置的 c 标记为 1
	if(first){// 找主颜色
		if(c[x][y])mcol[nt][1]=a[x][y];
		if(c[xx][yy])mcol[nt][1+(mcol[nt][1]>0)]=a[xx][yy];
	}
	int sx,sy,cnt=0;
	bool f=0;
	memset(d,0,sizeof(d));// 注意前后 d 的用处不一样，这里是用作 vis 数组
	while(!f){
		f=1;
		for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)if(c[i][j]&&!d[i][j]){sx=i,sy=j,f=0;}
		if(f)break;
		int tmp=calccnt(sx,sy);// 连通块大小
		cnt+=50*(tmp-3)*(tmp-3);// 计算出每个连通块的贡献
	}
	ans3+=cnt;
	memcpy(d,c,sizeof(d));// 这里 d 是作为临时数组找上一次影响到的位置
	int s;
	do{
		s=0;
		for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)if(d[i][j])s+=doop(i,j);// doop 是触发对应位置的特殊效果
		memcpy(d,c,sizeof(d));
	}while(s);
	for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)if(c[i][j])cursum+=a[i][j];// 计算当前和
}
```

接下来也是一大码量重点：牌型奖分。

因为有可能有两个主颜色，所以直接爆搜每一种情况，计算出对应得分并取最大值。

```cpp
pii cnt[10005];int ccnt;
void add(int v){// v 的位置 +1
	for(int i=1;i<=ccnt;i++)if(cnt[i].se==v){cnt[i].fi++;return;}
	cnt[++ccnt]={1,v};
}
void del(int v){// v 的位置 -1
	for(int i=1;i<=ccnt;i++)if(cnt[i].se==v){cnt[i].fi--;return;}
	assert(0);
}
int calcans4(){// 计算得分
	sort(cnt+1,cnt+ccnt+1,greater<pii>());
	if(cnt[1].fi==5)return 1000+cnt[1].se*10;
	if(cnt[1].fi==4)return 750+cnt[1].se*5;
	if(cnt[1].fi==3){
		if(cnt[2].fi==2) return 500+cnt[1].se*3+cnt[2].se;
		return 300+cnt[1].se*3;
	}
	if(cnt[1].fi==2){
		if(cnt[2].fi==2) return 200+cnt[1].se*2+cnt[2].se;
		return 100+cnt[1].se*2;// 这里没写 *2 调了两个小时
	}
	return 50+cnt[1].se;
}
int dfs(int now,int mx){// 直接爆搜，mx 是结束位置
	if(now>mx)return calcans4();
	int ans=0;
	add(mcol[now][1]);
	ans=dfs(now+1,mx);
	del(mcol[now][1]);
	if(mcol[now][2]){
		add(mcol[now][2]);
		ans=max(ans,dfs(now+1,mx));
		del(mcol[now][2]);
	}
	return ans;
}
```

于是，我们就做完了这道题。

[record](https://www.luogu.com.cn/record/130215328)
