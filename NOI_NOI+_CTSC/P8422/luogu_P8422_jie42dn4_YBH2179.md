#### 注意：本题解包含了对于具体得分变化情况的输出（就是说你可以拿去调试用），并且会具体讲解每个部分的实现（6k代码警告）

### 前言

首先这是一道大模拟。

对于这道题，非常好做的地方在于层次划分很干净，于是读完一遍题之后可以先把整个主函数打出来，然后慢慢打各个部分。

### Part 1：定义、输入、主函数

可以发现，一次消除结束之后棋子才会统一下落，所以可以用一个标记来标记即将被消除的棋子。

然后根据这个思路，读题理清主要步骤：

尝试交换两个棋子 -> 交换失败

尝试交换两个棋子 -> 交换成功（进入循环） => 标记此轮非特殊消除棋子 -> 计算**组合分数** -> 标记此轮特殊消除棋子（特殊消除依靠非特殊消除带动，所以可以排在这里） -> 计算**消除分数** -> 棋子下落 -> 检查下一轮非特殊消除棋子（如果没有则退出循环） => 计算**连锁分数** -> 计算**牌型分数**（如果可以的话）

以下 Part 则以此顺序区分。

代码里面有详细注释：

```
#include<bits/stdc++.h> //定义变量部分（有一些全局变量没有在这里给出来，到了对应部分会拿出来说的）
using namespace std;
struct xa{
	int w,sp,x; // w:颜色 sp:特殊能力 x:消除标记
};
int n,m,k,q,ax,ay,bx,by,ac=1,ans; // ac:记录终局分数，若出现无效操作则变为0
xa a[101][101];

void Input(){ //输入部分
	int i,j;
	for(i=1;i<=n;i++) for(j=1;j<=m;j++) cin>>a[i][j].w;
	for(i=1;i<=n;i++) for(j=1;j<=m;j++) cin>>a[i][j].sp;
}

int main() 
{
	int i,j;
	cin>>n>>m>>k>>q;
	Input();
	while(q--){
		cin>>ax>>ay>>bx>>by;
		if(!Right()) {ac=0; continue;} //简单判断交换是否合法（这里为了更好写把判断拆成了两部分，这里只是判断了交换本身的合法性，未判断交换后是否可以造成消除）
		Exchange(); //交换，以及交换后消除与下落的循环
		PaiXingPoint(); //计算牌型分数
	}
	ZhongJuPoint(); //计算终局分数
	cout<<ans;
	return 0;
}
```

至于上面提到的循环则在 Exchange() 函数里面。

### Part 1.5：简单判断合法性、主要循环

```
bool Right(){ //简单判断合法性
	int i,j=0;
	if(abs(ax-bx)==1 && ay==by) j=1;
	if(abs(ay-by)==1 && ax==bx) j=1; //是否相邻
	if(a[ax][ay].w==0 || a[bx][by].w==0) j=0; //是否交换到没有棋子的位置（即w=0）
	return j; 
}

int pw[6][3],pwm; //pw用来记录主颜色（影响牌型分数），pwm为指针，每5轮归零一次

void Exchange(){ //主要循环
	int i,j,av=0,r=1; // av:可以被消除的棋子数 r:当前轮数
	swap(a[ax][ay],a[bx][by]);
	pwm++;
	av+=FSCheck(ax,ay,a[ax][ay].w,1); av+=FSCheck(bx,by,a[bx][by].w,2); //交换后单独检查，可以用来判断交换是否成功，这一次交换若成功则将决定交换的主颜色
	while(av!=0){
		ZuHePoint(); //计算组合分数
		SPCheck(); //特殊消除检查
		XiaoChuPoint(r); //计算消除分数
		Fall(); //棋子下落
		r++; //轮数+1
		av=CMCheck(); //下一轮非特殊消除检查
	}
	if(r==1){ //如果交换失败，准备料理后事
		//cout<<"##### Wrong Step #####"<<endl;
		ac=0; swap(a[ax][ay],a[bx][by]); //终局分数失效，以及换回去
		pwm--; //不计入主颜色统计（你在前面++了pwm）
		return;
	}
	LianSuoPoint(r-1); //计算连锁分数
}
```

### Part 2：对一个格子的非特殊消除检查

交换成功之后的两个格子你需要进行一次检查，可以正好封在这个函数里面，当然进入消除和下落的循环之后，则需要给每个格子都执行一遍此函数。

```
int FSCheck(int x,int y,int c,int op){ //若op!=0则代表是交换成功之后的检查，在后面会影响主颜色
	int i,j,xr=-1,yr=-1,av=0;// xr yr:横纵两向联通同色块数，因为在两个循环都要算一遍自己，所以初始化为-1 av:可消除棋子数量
	i=x; while(a[i][y].w==c) {i--; xr++;} //这四行分别向四个方向延伸，寻找能否3/4/5连消
	i=x; while(a[i][y].w==c) {i++; xr++;}
	i=y; while(a[x][i].w==c) {i--; yr++;}
	i=y; while(a[x][i].w==c) {i++; yr++;}
	if(xr>=3){ //至少三连才能消
		av+=xr;
		i=x; while(a[i][y].w==c) {a[i][y].x=1; i++;} //打上消除标记
		i=x; while(a[i][y].w==c) {a[i][y].x=1; i--;}
	}
	if(yr>=3){
		av+=yr;
		i=y; while(a[x][i].w==c) {a[x][i].x=1; i++;}
		i=y; while(a[x][i].w==c) {a[x][i].x=1; i--;}
	}
	if(op==1) if(av) pw[pwm][1]=c; else pw[pwm][1]=0; //如果能消，分别记录两个可能的主颜色
	if(op==2) if(av) pw[pwm][2]=c; else pw[pwm][2]=0;
	return av;
}
```

### Part 3：计算组合分数

用 Dfs 即可（主要是比 Bfs 好写，懒），以及一定要理清楚一个棋子被算在组合分数里的三个条件。

```
int vis[101][101]; //记录去过的棋子（由于Dfs和ZuHePoint两个函数分开了所以只能开全局）

int Dfs(int x,int y,int c){ // c:当前颜色
	int i,j,sl=1; // sl:当前同色四联通待消除棋子数量
	vis[x][y]=1;
	if(a[x+1][y].x==1 && !vis[x+1][y] && a[x+1][y].w==c) sl+=Dfs(x+1,y,c); //条件是：这一轮将被消除、没去过并且同色
	if(a[x-1][y].x==1 && !vis[x-1][y] && a[x-1][y].w==c) sl+=Dfs(x-1,y,c);
	if(a[x][y+1].x==1 && !vis[x][y+1] && a[x][y+1].w==c) sl+=Dfs(x,y+1,c);
	if(a[x][y-1].x==1 && !vis[x][y-1] && a[x][y-1].w==c) sl+=Dfs(x,y-1,c);
	return sl;
}
void ZuHePoint(){
	int i,j,sl;
	for(i=1;i<=n;i++) for(j=1;j<=m;j++) vis[i][j]=0; //清零
	for(i=1;i<=n;i++){
		for(j=1;j<=m;j++){
			if(a[i][j].x==1 && !vis[i][j]){ //这一轮将被消除并且没去过
				sl=Dfs(i,j,a[i][j].w);
				ans+=50*(sl-3)*(sl-3); //计算
				//cout<<"### ANS ### ZuHe."<<50*(sl-3)*(sl-3)<<endl;
			}
		}
	}
}
```

### Part 4：检查特殊消除

一次特殊消除完了之后可能带动更多特殊消除，所以用 while 循环，然后用一个数组存一下待触发的消除即可一个一个检查。

```
int sp[10001][4],spm; // sp:一维是一个栈，二维分别记录特殊棋子的xy坐标 spm:栈顶指针

bool FindSP(){ //检查有无可触发特殊消除的棋子
	int i,j;
	for(i=1;i<=n;i++){
		for(j=1;j<=m;j++){
			if(a[i][j].w && a[i][j].x && a[i][j].sp){ //也是三个条件，这里需要满足sp!=0，是为了标记这个特殊棋子是否被用过（sp==0就是用过了）
				sp[++spm][1]=i;
				sp[spm][2]=j;
			}
		}
	}
	if(spm) return 1; //栈非空，有特殊消除
	else return 0;
}

void SPCheck(){
	int i,j;
	while(FindSP()){
		while(spm){ //一个一个出栈计算效果
			if(a[sp[spm][1]][sp[spm][2]].sp==1){
				for(j=1;j<=m;j++) if(a[sp[spm][1]][j].w) a[sp[spm][1]][j].x=1; //将作用范围还存在棋子全部打上消除标记
			}else if(a[sp[spm][1]][sp[spm][2]].sp==2){
				for(i=1;i<=n;i++) if(a[i][sp[spm][2]].w) a[i][sp[spm][2]].x=1;
			}else if(a[sp[spm][1]][sp[spm][2]].sp==3){
				for(j=1;j<=m;j++) if(a[sp[spm][1]][j].w) a[sp[spm][1]][j].x=1;
				for(i=1;i<=n;i++) if(a[i][sp[spm][2]].w) a[i][sp[spm][2]].x=1;
			}else if(a[sp[spm][1]][sp[spm][2]].sp==4){
				for(i=sp[spm][1]-1;i<=sp[spm][1]+1;i++){
					if(i<1 || i>n) i++;
					for(j=sp[spm][2]-1;j<=sp[spm][2]+1;j++){
						if(j<1 || j>n) j++;
						a[i][j].x=1;
					}
				}
			}else if(a[sp[spm][1]][sp[spm][2]].sp==5){
				for(i=sp[spm][1]-2;i<=sp[spm][1]+2;i++){
					if(i<1 || i>n) i++;
					for(j=sp[spm][2]-2;j<=sp[spm][2]+2;j++){
						if(j<1 || j>n) j++;
						a[i][j].x=1;
					}
				}
			}else if(a[sp[spm][1]][sp[spm][2]].sp==6){
				for(i=1;i<=n;i++){
					for(j=1;j<=m;j++){
						if(a[i][j].w==a[sp[spm][1]][sp[spm][2]].w) a[i][j].x=1;
					}
				}
			}
			a[sp[spm][1]][sp[spm][2]].sp=0; //标记已使用
			spm--; //栈顶指针
		}
	}
}
```

### Part 5： 计算消除分数、消除棋子

这两步简单粗暴，是可以放在一起的。

```
void XiaoChuPoint(int r){
	int i,j,cnt=0;
	for(i=1;i<=n;i++){
		for(j=1;j<=m;j++){
			if(a[i][j].w && a[i][j].x){
				cnt+=a[i][j].w; a[i][j].w=0; a[i][j].x=0; //加分，消除（w与x变为零标记消除）
			}
		}
	}
	//cout<<"### ANS ### XiaoChu."<<r*cnt<<endl;
	ans+=r*cnt;
}
```

### Part 6：棋子下落

对于每一列从下往上扫一遍，然后再按顺序放回去即可。

```
void Fall(){
	int i,j,lnm; // lnm:ln的指针
	xa ln[101]; // xa是a的结构体 ln:当前列下落后的棋子
	for(j=1;j<=m;j++){
		lnm=n+1;
		for(i=n;i>=1;i--){
			if(a[i][j].w) ln[--lnm]=a[i][j]; //lnm指针也是反扫，这样扫完可以直接对着位置替换
		}
		for(i=1;i<=lnm-1;i++){
			a[i][j].w=0; a[i][j].x=0; a[i][j].sp=0;
		}
		for(i=lnm;i<=n;i++){ //上面记得清空
			a[i][j]=ln[i];
		}
	}
}
```

### Part 7：下一轮非特殊消除棋子检查

因为之前的 FSCheck() 函数是对单个格子检查，所以这里可以直接对每个格子调用一次这个函数来检查全屏的非特殊消除情况。

```
int CMCheck(){
	int i,j,av=0;
	for(i=1;i<=n;i++){
		for(j=1;j<=m;j++){
			if(a[i][j].w) av+=FSCheck(i,j,a[i][j].w,0); //最后一个数是0，不计入主颜色的统计
		}
	}
	return av;
}
```

### Part 8: 计算连锁分数

消除与下落的循环结束，接下来计算连锁分数。

```
void LianSuoPoint(int r){
	//cout<<"### ANS ### LianSuo."<<80*(r-1)*(r-1)<<endl;
	ans+=80*(r-1)*(r-1);
}
```

### Part 9：计算牌型分数

比较繁琐的一步，每五次有效交换计算一次，这里使用了五层循环加两个桶的设计。

```
int PX(int p[6]){ //算牌型
	int i,j,t[101],c[6],h=0,hh=0;
	for(i=1;i<=k;i++) t[i]=c[i]=0; //初始化桶
	for(i=1;i<=5;i++) t[p[i]]++; //t[i]表示颜色i的牌有几张
	for(i=1;i<=k;i++) c[t[i]]++; //c[i]表示有i张牌的颜色有几个
	if(c[5]==1) return 1000+10*p[1];
	else if(c[4]==1){
		for(i=1;i<=k;i++) if(t[i]==4) h=i; //h标记颜色
		return 750+5*h;
	}else if(c[3]==1 && c[2]==1){
		for(i=1;i<=k;i++) if(t[i]==3) h=i; else if(t[i]==2) hh=i; //需要标记两种颜色
		return 500+h*3+hh;
	}else if(c[3]==1){
		for(i=1;i<=k;i++) if(t[i]==3) h=i;
		return 300+h*3;
	}else if(c[2]==2){
		for(i=1;i<=k;i++) if(hh && t[i]==2) h=i; else if(t[i]==2) hh=i; //颜色编号自动从小到大排，所以这里h一定大于hh
		return 200+h*2+hh;
	}else if(c[2]==1){
		for(i=1;i<=k;i++) if(t[i]==2) h=i;
		return 100+h*2;
	}else{
		for(i=1;i<=k;i++) if(t[i]==1) h=i;
		return 50+h;
	}
}
                         
void PaiXingPoint(){
	if(pwm<5) return;
	else pwm=0;
	int w1,w2,w3,w4,w5,zp[6],yns=0; //yns是对所有牌型的取max
	for(w1=1;w1<=2;w1++){
		for(w2=1;w2<=2;w2++){
			for(w3=1;w3<=2;w3++){
				for(w4=1;w4<=2;w4++){
					for(w5=1;w5<=2;w5++){
						if(pw[1][w1]==0 || pw[2][w2]==0 || pw[3][w3]==0 || pw[4][w4]==0 || pw[5][w5]==0) continue; //0代表之前交换时这个棋子没有触发非特殊消除，没有算入主颜色
						zp[1]=pw[1][w1]; zp[2]=pw[2][w2]; zp[3]=pw[3][w3]; zp[4]=pw[4][w4]; zp[5]=pw[5][w5];
						sort(zp+1,zp+6);
						yns=max(yns,PX(zp)); //zp即是五种主颜色
					}
				}
			}
		}
	}
	//cout<<"### ANS ### PaiXing."<<yns<<endl;
	ans+=yns;
}
```

### Part 10：计算终局分数

前面的标记 ac 如果还是 1 的话证明没有无效操作。

```
void ZhongJuPoint(){
	int i,j;
	if(ac==1){
		ans+=1000;
		//cout<<"### ANS ### ZhongJu."<<1000<<endl;
	}
	ac=1;
	for(i=1;i<=n;i++){
		for(j=1;j<=m;j++){
			if(a[i][j].w) ac=0; //检查是否全消除
		}
	}
	if(ac==1) ans+=10000;
	//if(ac==1) cout<<"### ANS ### ZhongJu."<<10000<<endl;
}
```

至此所有部分结束。

接下来放完整代码，这份代码去掉注释部分可以详细输出变化情况。

### 完整代码

```
#include<bits/stdc++.h>
using namespace std;
struct xa{
	int w,sp,x;
};
int n,m,k,q,ax,ay,bx,by,pw[6][3],pwm,ac=1,vis[101][101],ans,sp[10001][4],spm,u;
xa a[101][101];
void Input(){
	int i,j;
	for(i=1;i<=n;i++) for(j=1;j<=m;j++) cin>>a[i][j].w;
	for(i=1;i<=n;i++) for(j=1;j<=m;j++) cin>>a[i][j].sp;
}
int FSCheck(int x,int y,int c,int op){
	int i,j,xr=-1,yr=-1,av=0;
	i=x; while(a[i][y].w==c) {i--; xr++;}
	i=x; while(a[i][y].w==c) {i++; xr++;}
	i=y; while(a[x][i].w==c) {i--; yr++;}
	i=y; while(a[x][i].w==c) {i++; yr++;}
	if(xr>=3){
		av+=xr;
		i=x; while(a[i][y].w==c) {a[i][y].x=1; i++;}
		i=x; while(a[i][y].w==c) {a[i][y].x=1; i--;}
	}
	if(yr>=3){
		av+=yr;
		i=y; while(a[x][i].w==c) {a[x][i].x=1; i++;}
		i=y; while(a[x][i].w==c) {a[x][i].x=1; i--;}
	}
	if(op==1) if(av) pw[pwm][1]=c; else pw[pwm][1]=0;
	if(op==2) if(av) pw[pwm][2]=c; else pw[pwm][2]=0;
	return av;
}
int Dfs(int x,int y,int c){
	int i,j,sl=1;
	vis[x][y]=1;
	if(a[x+1][y].x==1 && !vis[x+1][y] && a[x+1][y].w==c) sl+=Dfs(x+1,y,c);
	if(a[x-1][y].x==1 && !vis[x-1][y] && a[x-1][y].w==c) sl+=Dfs(x-1,y,c);
	if(a[x][y+1].x==1 && !vis[x][y+1] && a[x][y+1].w==c) sl+=Dfs(x,y+1,c);
	if(a[x][y-1].x==1 && !vis[x][y-1] && a[x][y-1].w==c) sl+=Dfs(x,y-1,c);
	return sl;
}
int CMCheck(){
	int i,j,av=0;
	for(i=1;i<=n;i++){
		for(j=1;j<=m;j++){
			if(a[i][j].w) av+=FSCheck(i,j,a[i][j].w,0);
		}
	}
	return av;
}
void ZuHePoint(){
	int i,j,sl;
	for(i=1;i<=n;i++) for(j=1;j<=m;j++) vis[i][j]=0;
	for(i=1;i<=n;i++){
		for(j=1;j<=m;j++){
			if(a[i][j].x==1 && !vis[i][j]){
				sl=Dfs(i,j,a[i][j].w);
				ans+=50*(sl-3)*(sl-3);
				//cout<<"### ANS ### ZuHe."<<50*(sl-3)*(sl-3)<<endl;
			}
		}
	}
}
bool FindSP(){
	int i,j;
	for(i=1;i<=n;i++){
		for(j=1;j<=m;j++){
			if(a[i][j].w && a[i][j].x && a[i][j].sp){
				sp[++spm][1]=i;
				sp[spm][2]=j;
			}
		}
	}
	if(spm) return 1;
	else return 0;
}
void SPCheck(){
	int i,j;
	while(FindSP()){
		while(spm){
			if(a[sp[spm][1]][sp[spm][2]].sp==1){
				for(j=1;j<=m;j++) if(a[sp[spm][1]][j].w) a[sp[spm][1]][j].x=1;
			}else if(a[sp[spm][1]][sp[spm][2]].sp==2){
				for(i=1;i<=n;i++) if(a[i][sp[spm][2]].w) a[i][sp[spm][2]].x=1;
			}else if(a[sp[spm][1]][sp[spm][2]].sp==3){
				for(j=1;j<=m;j++) if(a[sp[spm][1]][j].w) a[sp[spm][1]][j].x=1;
				for(i=1;i<=n;i++) if(a[i][sp[spm][2]].w) a[i][sp[spm][2]].x=1;
			}else if(a[sp[spm][1]][sp[spm][2]].sp==4){
				for(i=sp[spm][1]-1;i<=sp[spm][1]+1;i++){
					if(i<1 || i>n) i++;
					for(j=sp[spm][2]-1;j<=sp[spm][2]+1;j++){
						if(j<1 || j>n) j++;
						a[i][j].x=1;
					}
				}
			}else if(a[sp[spm][1]][sp[spm][2]].sp==5){
				for(i=sp[spm][1]-2;i<=sp[spm][1]+2;i++){
					if(i<1 || i>n) i++;
					for(j=sp[spm][2]-2;j<=sp[spm][2]+2;j++){
						if(j<1 || j>n) j++;
						a[i][j].x=1;
					}
				}
			}else if(a[sp[spm][1]][sp[spm][2]].sp==6){
				for(i=1;i<=n;i++){
					for(j=1;j<=m;j++){
						if(a[i][j].w==a[sp[spm][1]][sp[spm][2]].w) a[i][j].x=1;
					}
				}
			}
			a[sp[spm][1]][sp[spm][2]].sp=0;
			spm--;
		}
	}
}
void XiaoChuPoint(int r){
	int i,j,cnt=0;
	for(i=1;i<=n;i++){
		for(j=1;j<=m;j++){
			if(a[i][j].w && a[i][j].x){
				cnt+=a[i][j].w; a[i][j].w=0; a[i][j].x=0;
			}
		}
	}
	//cout<<"### ANS ### XiaoChu."<<r*cnt<<endl;
	ans+=r*cnt;
}
void Fall(){
	int i,j,lnm;
	xa ln[101];
	for(j=1;j<=m;j++){
		lnm=n+1;
		for(i=n;i>=1;i--){
			if(a[i][j].w) ln[--lnm]=a[i][j];
		}
		for(i=1;i<=lnm-1;i++){
			a[i][j].w=0; a[i][j].x=0; a[i][j].sp=0;
		}
		for(i=lnm;i<=n;i++){
			a[i][j]=ln[i];
		}
	}
}
void LianSuoPoint(int r){
	//cout<<"### ANS ### LianSuo."<<80*(r-1)*(r-1)<<endl;
	ans+=80*(r-1)*(r-1);
}
void Exchange(){
	int i,j,av=0,r=1;
	swap(a[ax][ay],a[bx][by]);
	pwm++;
	av+=FSCheck(ax,ay,a[ax][ay].w,1); av+=FSCheck(bx,by,a[bx][by].w,2);
	while(av!=0){
		ZuHePoint(); 
		SPCheck();
		XiaoChuPoint(r);
		Fall();
		r++;
		av=CMCheck();
	}
	if(r==1){
		//cout<<"##### Wrong Step #####"<<endl;
		ac=0; swap(a[ax][ay],a[bx][by]);
		pwm--;
		return;
	}
	LianSuoPoint(r-1);
}
int PX(int p[6]){
	int i,j,t[101],c[6],h=0,hh=0;
	for(i=1;i<=k;i++) t[i]=c[i]=0;
	for(i=1;i<=5;i++) t[p[i]]++;
	for(i=1;i<=k;i++) c[t[i]]++;
	if(c[5]==1) return 1000+10*p[1];
	else if(c[4]==1){
		for(i=1;i<=k;i++) if(t[i]==4) h=i;
		return 750+5*h;
	}else if(c[3]==1 && c[2]==1){
		for(i=1;i<=k;i++) if(t[i]==3) h=i; else if(t[i]==2) hh=i;
		return 500+h*3+hh;
	}else if(c[3]==1){
		for(i=1;i<=k;i++) if(t[i]==3) h=i;
		return 300+h*3;
	}else if(c[2]==2){
		for(i=1;i<=k;i++) if(hh && t[i]==2) h=i; else if(t[i]==2) hh=i;
		return 200+h*2+hh;
	}else if(c[2]==1){
		for(i=1;i<=k;i++) if(t[i]==2) h=i;
		return 100+h*2;
	}else{
		for(i=1;i<=k;i++) if(t[i]==1) h=i;
		return 50+h;
	}
}
void PaiXingPoint(){
	if(pwm<5) return;
	else pwm=0;
	int w1,w2,w3,w4,w5,zp[6],yns=0;
	for(w1=1;w1<=2;w1++){
		for(w2=1;w2<=2;w2++){
			for(w3=1;w3<=2;w3++){
				for(w4=1;w4<=2;w4++){
					for(w5=1;w5<=2;w5++){
						if(pw[1][w1]==0 || pw[2][w2]==0 || pw[3][w3]==0 || pw[4][w4]==0 || pw[5][w5]==0) continue;
						zp[1]=pw[1][w1]; zp[2]=pw[2][w2]; zp[3]=pw[3][w3]; zp[4]=pw[4][w4]; zp[5]=pw[5][w5];
						sort(zp+1,zp+6);
						yns=max(yns,PX(zp));
					}
				}
			}
		}
	}
	//cout<<"### ANS ### PaiXing."<<yns<<endl;
	ans+=yns;
}
void ZhongJuPoint(){
	int i,j;
	if(ac==1){
		ans+=1000;
		//cout<<"### ANS ### ZhongJu."<<1000<<endl;
	}
	ac=1;
	for(i=1;i<=n;i++){
		for(j=1;j<=m;j++){
			if(a[i][j].w) ac=0;
		}
	}
	if(ac==1) ans+=10000;
	//if(ac==1) cout<<"### ANS ### ZhongJu."<<10000<<endl;
}
bool Right(){
	int i,j=0;
	if(abs(ax-bx)==1 && ay==by) j=1;
	if(abs(ay-by)==1 && ax==bx) j=1;
	if(a[ax][ay].w==0 || a[bx][by].w==0) j=0;
	return j; 
}
int main()
{
	int i,j;
	cin>>n>>m>>k>>q;
	Input();
	while(q--){
		cin>>ax>>ay>>bx>>by;
		if(!Right()) {ac=0; continue;}
//		cout<<"---------- ROUND "<<u++<<" ----------"<<endl;
//		cout<<"a[i][j].w"<<endl;
//		for(i=1;i<=n;i++){
//			for(j=1;j<=m;j++) cout<<a[i][j].w<<' ';
//			cout<<endl;
//		}
//		cout<<"a[i][j].sp"<<endl;
//		for(i=1;i<=n;i++){
//			for(j=1;j<=m;j++) cout<<a[i][j].sp<<' ';
//			cout<<endl;
//		}
//		cout<<"----------"<<endl;
		Exchange();
		PaiXingPoint();
	}
	ZhongJuPoint();
	cout<<ans;
	return 0;
}
```
