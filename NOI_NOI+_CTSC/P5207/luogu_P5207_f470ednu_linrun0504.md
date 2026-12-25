## 个人理解 and 此类题目做法

本人第一次写题解，请大家多多关照，同时也感谢管理员的帮助，在评论区提出建议，我会进行改正。

其实这道题好几种操作都没有用，主要是必须得会最短路和提交方法，如果会，那么这道题就是水题啦！

### 此类题目做法：

1. 将题目最下方的 checker.cpp 和（题号）_input.zip下载。

2. 保存到文件夹。

3. 创建一个 .cpp 文件，文件名就是本题的英文名 （oldcomputer）。

将所有文件放进同一个文件夹，在程序中写入文件输入输出，之后输入 $x,n,m$，$x$ 代表测试点编号，直接特判写程序。

4. 在文件夹中创建一个 run.bat，再右键编辑，拿这道题举例子，在 run.bat 中写入

```LateX
checker.exe oldcomputer1.in oldcomputer1.out oldcomputer.ans
pause
```

它可以帮你检查错误，他会显示正确或错误，在显示 ok 后编辑。

```LateX
将
oldcomputer1.in oldcomputer1.out 
改成
oldcomputer2.in oldcomputer2.out
将数字改成下一个测试点的编号
```

5. 将所有正确的 .out 文件压缩成 .zib 压缩包之后提交文件或者直接提交程序。

## 理解题目

第一眼看到题目，将近 15 种操作！但是不一定需要用，让我们开始理解题目。

首先题目给了很多种操作，让我们完成一些任务，我们就需要在我们自己的程序中输出一个程序完成题目给的任务，最后输出那些步骤。

### 需要注意的地方：

1. 如果要从一个远古计算机（有变量）传一个变量到另一个远古计算机，需要要像以下格式：
```cpp
read x a //将a赋值成x->(当前编号计算机)数据线上的值
……
          //操作
……
write a x //将a传入 (当前编号计算机)->x的数据线
```
2. 在使用
```
jz jmp jnz jgz jsz
```
这 5 个功能时需要注意跳转的行数，可以在之前加上
```cpp
add a val //将a的值加上val
```

3. 子任务中说输入一些数字，数字个数没有给出，说明需要利用题目中的这句话：一台远古计算机如果执行完了最后一条指令，将会重新从第一条指令开始执行。

### 子任务 1 的意思：

用题目中的操作实现在计算机 1 输入一些数，按顺序输出（因为在样例中只有一个计算机）。

### 子任务 2 的意思：

输入一个数 $k$，在题目中保证了斐波那契数列的第 $k$ 项 $\le10^9$，所以不用考虑高精度，直接打表输出数列的第 $k$ 项，公式：$f_n=f_{n-1}+f_{n-2}$

### 子任务 3 的意思：

在计算机 1 输入一些数字，在输入样例中的 n 号计算机按顺序输出输入的数（BFS 模版，因为 1 不一定能去到 n）。

### 子任务 4 的意思：

在 1 到 50 号计算机各输入一个数，在 51 到 100 各输出一个数，不用按顺序输出。

需要注意的是 1 号计算机可能有去 64 或 91 号计算机的路径，但是 2 号计算机只有去 91 号计算机的路径。

于是就可以使用多源最短路模板来解决。

### 子任务 5 的意思：

在计算机 1 到 10 号计算机各输入一个数，每个数在 $101-i$ 号计算机输出，其中 $i$ 为输入的计算机编号。

那么让我们来解决这些问题！

## 问题解决

### 子任务 1 的解法：

利用题目中给出的计算机在执行完一轮后没完成任务会继续再来一轮，所以直接输出即可。

```cpp
x=read(),n=read(),m=read();
if(x==1)
{
	cout<< "node 1\n";
	cout<< "read 0 a\n";
	cout<< "write a 0\n";
}
```

### 子任务 2 的解法：

打表到 50 ，直接输出即可，但是要注意**跳转的行数！**

```cpp
x=read(),n=read(),m=read();
else if(x==2)
{
	int f[55]={0};
	f[0]=0; f[1]=1;
	for(int i=2;i<=50;i++) f[i]=f[i-1]+f[i-2];
	cout<< "node 1\n";
	cout<< "read 0 a\n";
	cout<< "add a 4\n";
	cout<< "jgz a a\n";
	for(int i=0;i<=50;i++) cout<< "write "<<f[i]<< " 0\n";
}
```

### 子任务 3 的解法：

标准 BFS，直接套模板即可。


```cpp
x=read(),n=read(),m=read();
else if(x==3)
{
	bool vis[N]={false};
	int pre[N]={0};
	queue<int> q;
	q.push(n),vis[n]=true,pre[n]=0;
	for(int i=1,u,v;i<=m;i++)
	{
		cin>>u>>v;
		G[u].emplace_back(v);
		G[v].emplace_back(u);
	}
	while(!q.empty())
	{
		int u=q.front(); q.pop();
		for(int v:G[u])
		{
			if(!vis[v]) q.push(v),vis[v]=true,pre[v]=u;
		}
	}
	for(int i=1,v=0;v!=n;v=i,i=pre[i])
	{
		cout<< "node "<<i<< "\n";
		cout<< "read "<<v<< " a\n";
		cout<< "write a "<<pre[i]<< "\n";
	}
}
```

### 子任务 4 的解法：

多源最短路，51 到 100 号计算机为源，跑一遍 BFS 记录时间，把那些路径结合起来，在输出时按照时间输出，在模板上修改即可。


```cpp
x=read(),n=read(),m=read();
else if(x==4)
{
	int k=50;
	for(int i=1,u,v;i<=m;i++)
	{
		u=read(),v=read();
		G[u].emplace_back(v);
		G[v].emplace_back(u);
	}
	memset(dis,0x3f,sizeof(dis));
	queue<int> q1;
	for(int i=k+1;i<=2*k;i++) dis[i]=0,inq[i]=true,q1.push(i);
	while(!q1.empty())
	{
		int u=q1.front(); 
		for(int v:G[u])
		{
			if(dis[u]+1<dis[v]){
				dis[v]=dis[u]+1; if(inq[v]) continue;
				inq[v]=true; q1.push(v);
			}
		}
		q1.pop(); inq[u]=false;
	}
	queue<int> q2;
	for(int i=1;i<=k;i++) q2.push(i),Ans[i].push_back(pair<int ,int>(0,0));
	
	while(!q2.empty())
	{
		int u=q2.front(),cnt=0; q2.pop(); 
		for(int v:G[u]){if(dis[u]==dis[v]+1) cnt=v;}
		cout<< "node "<<u<< "\n";
		sort(Ans[u].begin(),Ans[u].end());
		for(pair<int ,int> ANS:Ans[u])
		{
			cout<< "read "<<ANS.second<< " a\n"; cout<< "write a "<<cnt<< "\n";
			Ans[cnt].emplace_back(pair<int ,int>(ANS.first+1,u));
		}
		if(cnt) q2.push(cnt); //注意这一步
	}
}
```

### 子任务 5 的解法：

这道题和上一题差不多，只是确定了终点和起点，直接跑 10 次 BFS，标记时间后输出出现多步即可。

需要注意的是回溯的终止条件（还有子任务 3）。


```cpp
x=read(),n=read(),m=read();
else if(x==5)
{
	int k=10;
	for(int i=1;i<=k;i++) t[i][0]=t[i][1]=true;
	for(int i=1,u,v;i<=m;i++)
	{
		u=read(),v=read();
		G[u].emplace_back(v);
		G[v].emplace_back(u);
	}
	for(int i=1;i<=k;i++)
	{
		int st=i,ed=101-i;
		memset(pre,0,sizeof(pre));
		memset(dis,0x3f,sizeof(dis));
		queue<int> q; q.push(st),inq[st]=true,dis[st]=0;
		while(!q.empty())
		{
			int u=q.front(); 
			for(int v:G[u])
			{
				int w=dis[u]+1;
				while(t[v][w]||t[v][w+1]) w++;
				if(w<dis[v]){
					dis[v]=w; pre[v]=u; if(inq[v]) continue;
					inq[v]=true;q.push(v);
				}
			}
			q.pop(); inq[u]=false; 
		}
		for(int u=ed,v=0;u;u=pre[u])
		{
			t[u][dis[u]]=t[u][dis[u]+1]=true;
			ans[u].emplace_back((node){pre[u],v,dis[u]}); v=u;
		}
	}
	for(int i=1;i<=n;i++)
	{
		if(ans[i].empty()) continue; 
		sort(ans[i].begin(),ans[i].end(),cmp);
		cout<< "node "<<i<< "\n"; for(node ANS:ans[i]) cout<< "read "<< ANS.su<< " a\nwrite a "<<ANS.sv<< "\n";
	}
}
```
## 最终答案
由于答案太长，放在了[这里](https://www.luogu.com.cn/paste/103n390j)。
