@wine 大佬发的并不是正解，生成一张全为0的大图就可以让他的程序跑到3s左右……
（无意diss）

然后看了一下好像通过的程序跑得时间都差不多啊，看来思路都是从他这边学习的

此题原身为poj 1038。

开始时并不会做，然后看了网上n篇题解才搞明白

用三进制数表示每一个状态，然后以行号为阶段，相邻两行用dfs来进行转移

详细可见[我的cnblog](https://www.cnblogs.com/Rorshach/p/9279058.html)

这里给出dfs的代码

```cpp
/* pre 为上一行状态 i为当前行，j为当前状态，
cnt为格子数目，tmp为当前压缩后整行状态*/
void dfs(int i, int j, int cnt, int tmp){
	int k;
	dp[i & 1][tmp] = max(dp[i & 1][tmp], cnt);
	if(j >= m) return ;
	/*放上3行2列的格子
	  如果该层状态和前一层的状态都允许 那么就放上格子继续搜下去*/
	if(!pre[j] && !pre[j + 1] && !now[j] && !now[j + 1]){
		now[j] = now[j + 1] = 2;  //放格子之后状态就都是2了
		k = trans(now); dfs(i, j + 2, cnt + 1, k);//因为两格都被覆盖，跳过去搜
		now[j] = now[j + 1] = 0;  //回溯
	}
	/*放上2行3列的格子
	 这个就只跟你当前的状态有关了*/
	if(j < m - 1 && !now[j] && !now[j + 1] && !now[j + 2]){
		now[j] = now[j + 1] = now[j + 2] = 2; //同样修改 搜下去 回溯
		k = trans(now);  dfs(i, j + 3, cnt + 1, k);
		now[j] = now[j + 1] = now[j + 2] = 0;
	}
	dfs(i, j + 1, cnt, tmp);
	return ;
}
```
