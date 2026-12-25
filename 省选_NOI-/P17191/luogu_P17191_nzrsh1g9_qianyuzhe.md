纪念一下独自过 $9$ 题带飞队友。

![](https://cdn.luogu.com.cn/upload/image_hosting/wz9jvx65.png)

最简单的做法应该是搜索，讲一下代码实现吧。我们可以找出机枪兵和两只跳虫的生命值和位置，在此基础上做记忆化搜索，并不需要动态更新地图。跳虫的移动可以用 BFS 实现。

讲一下赛时遇到的几个坑点：

- （第一发罚时）机枪兵移动不一定劣，因为这有可能把跳虫引到相同位置从而减少其伤害。
- （第二发罚时）两个跳虫在相同位置时，机枪兵一回合仍然只能打一个。
- （第三发罚时）需要极其注意记忆化和回溯的实现。
- （第四发罚时）两只跳虫的移动与攻击是同时进行的，避免一个移动后和另一个重合导致的攻击算少。
- （第五发罚时）需要极其注意跳虫移动与攻击的实现。
- （第六发罚时）判断机枪兵死亡不能用 `!m`，因为跳虫一回合可能造成两点伤害把机枪兵打到 $-1$。

::::success[赛时代码]{open}
```cpp
#include<bits/stdc++.h>
using namespace std;
int r,m,mx,my,z1,z2,zx1,zx2,zy1,zy2;
string s[5];
map<tuple<int,int,int,int,int,int,int,int,int>,int>f;
void bfs(){
	int x,y,d[5][5];
	queue<pair<int,int> >q;
	q.emplace(mx,my);
	memset(d,0x3f,sizeof d);
	d[mx][my]=0;
	while(!q.empty()){
		x=q.front().first;
		y=q.front().second;
		q.pop();
		if(x&&s[x-1][y]!='1'&&d[x-1][y]>d[x][y]+1){
			d[x-1][y]=d[x][y]+1;
			q.emplace(x-1,y);
		}
		if(y&&s[x][y-1]!='1'&&d[x][y-1]>d[x][y]+1){
			d[x][y-1]=d[x][y]+1;
			q.emplace(x,y-1);
		}
		if(x<4&&s[x+1][y]!='1'&&d[x+1][y]>d[x][y]+1){
			d[x+1][y]=d[x][y]+1;
			q.emplace(x+1,y);
		}
		if(y<4&&s[x][y+1]!='1'&&d[x][y+1]>d[x][y]+1){
			d[x][y+1]=d[x][y]+1;
			q.emplace(x,y+1);
		}
	}
	if(z1&&abs(mx-zx1)+abs(my-zy1)==1&&z2&&zx1==zx2&&zy1==zy2)m++;
	if(z1){
		if(abs(mx-zx1)+abs(my-zy1)==1)m--;
		else if(zy1&&d[zx1][zy1-1]<d[zx1][zy1])zy1--;
		else if(zx1&&d[zx1-1][zy1]<d[zx1][zy1])zx1--;
		else if(zy1<4&&d[zx1][zy1+1]<d[zx1][zy1])zy1++;
		else if(zx1<4&&d[zx1+1][zy1]<d[zx1][zy1])zx1++;
	}
	if(z2){
		if(abs(mx-zx2)+abs(my-zy2)==1)m--;
		else if(zy2&&d[zx2][zy2-1]<d[zx2][zy2])zy2--;
		else if(zx2&&d[zx2-1][zy2]<d[zx2][zy2])zx2--;
		else if(zy2<4&&d[zx2][zy2+1]<d[zx2][zy2])zy2++;
		else if(zx2<4&&d[zx2+1][zy2]<d[zx2][zy2])zx2++;
	}
}
void dfs(int n){
	if(n>=r||f.count(make_tuple(m,mx,my,z1,zx1,zy1,z2,zx2,zy2))&&f[make_tuple(m,mx,my,z1,zx1,zy1,z2,zx2,zy2)]<=n)return;
	f[make_tuple(m,mx,my,z1,zx1,zy1,z2,zx2,zy2)]=n;
	if(!z1&&!z2){
		r=min(r,n);
		return;
	}
	if(m<=0||n==34)return;
	int _m=m,_mx=mx,_my=my,_z1=z1,_zx1=zx1,_zy1=zy1,_z2=z2,_zx2=zx2,_zy2=zy2;
	if(z1){
		z1--;
		bfs();
		dfs(n+1);
		m=_m;
		mx=_mx;
		my=_my;
		z1=_z1;
		zx1=_zx1;
		zy1=_zy1;
		z2=_z2;
		zx2=_zx2;
		zy2=_zy2;
	}
	if(z2){
		z2--;
		bfs();
		dfs(n+1);
		m=_m;
		mx=_mx;
		my=_my;
		z1=_z1;
		zx1=_zx1;
		zy1=_zy1;
		z2=_z2;
		zx2=_zx2;
		zy2=_zy2;
	}
	if(mx&&s[mx-1][my]!='1'&&!(mx-1==zx1&&my==zy1&&z1||mx-1==zx2&&my==zy2&&z2)){
		mx--;
		bfs();
		dfs(n+1);
		m=_m;
		mx=_mx;
		my=_my;
		z1=_z1;
		zx1=_zx1;
		zy1=_zy1;
		z2=_z2;
		zx2=_zx2;
		zy2=_zy2;
	}
	if(my&&s[mx][my-1]!='1'&&!(mx==zx1&&my-1==zy1&&z1||mx==zx2&&my-1==zy2&&z2)){
		my--;
		bfs();
		dfs(n+1);
		m=_m;
		mx=_mx;
		my=_my;
		z1=_z1;
		zx1=_zx1;
		zy1=_zy1;
		z2=_z2;
		zx2=_zx2;
		zy2=_zy2;
	}
	if(mx<4&&s[mx+1][my]!='1'&&!(mx+1==zx1&&my==zy1&&z1||mx+1==zx2&&my==zy2&&z2)){
		mx++;
		bfs();
		dfs(n+1);
		m=_m;
		mx=_mx;
		my=_my;
		z1=_z1;
		zx1=_zx1;
		zy1=_zy1;
		z2=_z2;
		zx2=_zx2;
		zy2=_zy2;
	}
	if(my<4&&s[mx][my+1]!='1'&&!(mx==zx1&&my+1==zy1&&z1||mx==zx2&&my+1==zy2&&z2)){
		my++;
		bfs();
		dfs(n+1);
		m=_m;
		mx=_mx;
		my=_my;
		z1=_z1;
		zx1=_zx1;
		zy1=_zy1;
		z2=_z2;
		zx2=_zx2;
		zy2=_zy2;
	}
}
int main(){
	int z,i,j;
	cin.tie(0)->sync_with_stdio(0);
	while(cin>>s[0]>>s[1]>>s[2]>>s[3]>>s[4]>>m>>z){
		for(i=0;i<5;i++){
			for(j=0;j<5;j++){
				if(s[i][j]=='M'){
					mx=i;
					my=j;
				}
				if(s[i][j]=='Z'){
					zx1=i;
					zy1=j;
				}
				if(s[i][j]=='z'){
					zx2=i;
					zy2=j;
				}
			}
		}
		z1=z2=z;
		r=35;
		f.clear();
		dfs(0);
		if(r>34)cout<<"LOSE\n";
		else cout<<"WIN\n"<<r<<'\n';
	}
}
```
::::
