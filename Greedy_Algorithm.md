# 基础                                    
## 两个性质                
1、贪心选择性质                             
所求问题的最优解，可以通过一些列局部最优的选择来达到。即每一步的贪心选择，绝对不会影响后续产生全局最优解。                
**证明方法：（反证法）**                
· 假设存在一个全局最优解，它没有包含贪心选出的那一步。                        
· 然后通过“替换”操作，把最优解里的其他元素换成贪心选择的元素，证明替换后结果不会变差。                  
· 如果能替换成功，说明贪心选择是安全的。                  
2、最优子结构        
原问题最优解包含了子问题的最优解        

## 与动态规划的对比                  
1、决策方式：贪心只看眼前，做出局部最优选择；DP则统筹全局，保留所有可能的状态。                  
2、遍历方向：贪心通常是一维遍历；DP通常二位填表或递归+记忆化。            
3、贪心当前选择不影响后续状态；DP当前状态依赖于前一个状态的转移。              
4、贪心不能保证最优，必须严格证明贪心选择性质；DP一定能保证最优。                  
5、贪心复杂度极低；DP较慢。                    

**排序是贪心的前置条件**                

# 活动安排问题（区间调度问题）                   
## 问题描述                    
一个会议室有`n`个活动想要使用，每个活动`i`都有一个开始时间`si`和结束时间`fi`。如果两个活动的时间段没有重叠，则称他们是相容的。在给定的活动集合中，选出最多个互相相容的活动。                  

## 算法思想                    
优先选结束时间最早的，即`fi`最小的。                
贪心选择性质的证明：反证法（交换论证）                            
1. 假设存在一个全局最优解，记为A。                  
2. 在这个最优解中，第一个活动是a1，但a1不是结束时间最早的活动，结束时间最早的活动记为b1。                
3. 因为b1的结束时间早于a1，所以把a1替换成b1，集合A'中剩下的活动依然不会与b1冲突。                  
4. 替换后，A'包含的活动数量与A相同，且也是最优解。                    
5. 这说明**一定存在一个包含结束时间最早活动的全局最优解**。所以贪心选择是安全的。                  

## 代码实现
```c
// 定义活动结构体
struct Activity {
    int start;
    int finish;
};

// 按结束时间从早到晚排序
bool cmp(const Activity& a, const Activity& b) {
    return a.finish < b.finish;
}

    // 1. 贪心前置：按结束时间排序
    sort(acts.begin(), acts.end(), cmp);

    int count = 1; // 第一个活动（结束最早的）必选
    int last_finish = acts[0].finish; // 记录上一个选中活动的结束时间

    // 2. 贪心选择：遍历后续活动
    for (int i = 1; i < acts.size(); i++) {
        // 如果当前活动的开始时间 >= 上一个活动的结束时间
        if (acts[i].start >= last_finish) {
            count++;                    // 选中该活动
            last_finish = acts[i].finish; // 更新结束时间
        }
    }
```

# 最优装载       
## 问题描述
一批集装箱共`n`个，要装上载重量为`C`的轮船，第`i`个集装箱的重量为`wi`，装载的总重量不得超过载重量。                    
目标：装入最多数量的集装箱。                    

## 算法思路                        
优先选重量最小的。                 
        
## 代码实现
```c
sort(w.begin(), w.end());            

int current_weight = 0;            
int count = 0;            

for (int i = 0; i < n; i++){        
    if(current_weight + w[i] <= C){        
        current_weight += w[i];        
        count++;        
    }else{
        break;
    }
}
```

## 贪心选择性质证明                    
反证法：                
1、假设存在一个全局最优解，设为A；                
2、在A中，如果第一个被选中的元素不是全局最轻的箱子（设为x），而是另一个箱子y；                    
3、因为x是最轻的，用x替换y，总重量依然不会超过C；                        
4、替换后，我们得到一个同样数量、甚至能装更多的最优解；                    
5、因此，必然存在一个包含最轻箱子x的全局最优解，证明了贪心选择成立。                       

            
# 哈夫曼编码            
## 问题背景                
在数据传输中，需要将字符转成二进制01串。                   
需要设计一种变长编码，让出现频率高的字符用短编码，频率低的用长编码，从而让总编码长度最短。                    
**前缀码**：为了保证解码时不产生歧义，任何字符的编码都不能是另一个字符编码的前缀。                    

## 算法思想            
本质上构建一棵哈夫曼树。                    
1. 把每个字符看作一个节点，节点的权值是它的出现频率。                    
2. 每次森林中挑出权值最小的两个节点，把它们作为左右子树，合并成一个新的父节点。                
3. 新父节点的权值 = 左右子节点的权值之和。                
4. 把这个新节点放回森林，重复上述步骤，直到只剩下一棵树，即为哈夫曼树。        

## 代码实现        
```c
#include <iostream>
#include <queue>
#include <vector>

using namespace std;

// 小顶堆，存放权值
priority_queue<int, vector<int>, greater<int>> pq;

int main() {
    int n; 
    cin >> n; // 字符种类数
    for (int i = 0; i < n; i++) {
        int freq;
        cin >> freq;
        pq.push(freq);
    }

    int total_cost = 0; // 记录 WPL

    // 贪心合并过程
    while (pq.size() > 1) {
        int a = pq.top(); pq.pop();
        int b = pq.top(); pq.pop();
        
        int sum = a + b; // 合并权值
        total_cost += sum; // 累加总代价
        pq.push(sum); // 放回森林
    }

    cout << "最小总编码长度 (WPL): " << total_cost << endl;
    return 0;
}
```

## 复杂度分析                            
时间复杂度：O(N logN)。                                    
空间复杂度：O(N)。                            
                    
## 拓展                                        
1. 哈夫曼编码不唯一，因为每次挑选最小的两个节点时，如果权值相同，怎么选都可以；而且左右子树的0和1可以互换，但最小总编码长度WPL是唯一且固定的。                
2. 贪心选择性质证明：                    
频率最小的两个字符，一定是在哈夫曼树的最深层，且可以互为兄弟节点。把它们合并后，问题规模缩减，依然具有最优子结构。通过数学归纳，贪心合并始终能得到最优解。                                        


# 单源最短路径问题（Dijkstra算法）                    
## 问题描述                     
给一个有向或无向带权图G以及一个源点S，求出源点S到图中所有其他顶点v的最短路径长度。                            
           
**松弛操作**                   
把路径想象成一根绷紧的橡皮筋，发现更短的路时，橡皮筋变松。                    
公式：dist[v] = min(dist[v], dist[u] + w(u, v))                    
只要存在一条经过 u 到 v 的路比当前记录的更短，就更新dist[v]。                    
        
## 算法思想            
维护一个已确定最短路径的节点集合。每次贪心地从未确定的节点中，选出距离源点最近的那个，然后去更新他的所有邻居。                    
用优先队列维护{距离，节点}，适合稀疏图。                    

## 代码实现                
```c
    // 邻接表存储图
    vector<vector<pair<int, int>>> adj(n + 1);
    for (int i = 0; i < m; i++) {
        int u, v, w;
        infile >> u >> v >> w;
        adj[u].push_back({v, w});
    }

    // 小顶堆优先队列，存储 {距离, 节点编号}
    priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;

    vector<int> dist(n + 1, INF);

    //处理源点
    dist[s] = 0; 
    pq.push({0, s});

    // 核心算法逻辑
    while (!pq.empty()) {
        int d = pq.top().first;
        int u = pq.top().second;
        pq.pop();//删除

        // 过滤冗余的过期数据
        if (d > dist[u]) continue;

        for (auto edge : adj[u]) {
            int v = edge.first;
            int w = edge.second;

            // 松弛操作
            if (dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                pq.push({dist[v], v});
            }
        }
    }
```

## 复杂度分析                    
时间复杂度：O(M log N)                    


# 最小生成树                    
## 问题定义                
· 生成树：一个连通图的生成树，是包含图中所有顶点的一个极小连通子图（恰好有`N`歌顶点和`N - 1`条边，无环）。                
· 最小生成树：在带权连通图中，所有生成树中边权之和最小的那一棵。                                
· 使用前提：图必须是连通无向图。如果图不连通，只能求“最小生成森林”。        

关键性质：**切分定理**                    
将图的顶点分成两个集合`S`和`V - S`。如果一条边的一个端点在`S`，另一个在`V - S`，且这条边是所有跨越这两个集合的边中权值最小的，那么这条边一定属于某棵最小生成树。这是Prim和Krustal算法成立的共同理论基础。            

## 一、Prim算法            
1. 任选一个顶点作为起点，加入生成树集合U。
2. 维护一个`minDist`数组，记录每个未加入顶点到集合U的最短边权。
3. 每次从`minDist`中选出值最小的顶点v，将其加入U，并将边权累加到总代价。
4. 用新加入的顶点v去更新其他未加入顶点到U的距离。
5. 重复N-1次，直到所有点都在U中。        

复杂度：朴素版O(N^2)，适合稠密图（边多）；优先队列优化版O(M log N)，适合稀疏图。            

代码实现：
```c
// 类似 Dijkstra，但是 dist 存的是到生成树集合的最短距离
priority_queue<pair<int, int>, vector<pair<int, int>>, greater<>> pq;
vector<int> minDist(n + 1, INF);
vector<bool> inMST(n + 1, false);
minDist[1] = 0;
pq.push({0, 1});
int total_weight = 0;

while (!pq.empty()) {
    auto [d, u] = pq.top(); pq.pop();
    if (inMST[u]) continue; // 已经加入生成树，跳过冗余
    inMST[u] = true;
    total_weight += d;      // 累加边权

    for (auto [v, w] : adj[u]) {
        if (!inMST[v] && w < minDist[v]) {
            minDist[v] = w;
            pq.push({w, v});
        }
    }
}
```

## 二、 Krustal算法
1. 将图中所有边按权值从小到大排序。
2. 初始化并查集，每个顶点自成一个集合。        
3. 遍历排序后的边，对于每条边（u，v, w）：                    
   · 若u和v不在同一个集合，则选中该边，总代价加w，并将u和v所在的集合合并。                    
   · 若在同一个集合，丢弃。（防止成环）                    
4. 当选中的边数达到`N - 1`时结束。            

**复杂度**
排序开销：O(M log N)                
并查集操作：近似O(M α(N))                    
总复杂度：O(M log M)。适合稀疏图。            

代码实现：
```c
struct Edge { int u, v, w; };
vector<Edge> edges;
sort(edges.begin(), edges.end(), [](Edge a, Edge b){ return a.w < b.w; });

// 并查集
vector<int> parent(n + 1);
for (int i = 1; i <= n; i++) parent[i] = i;
function<int(int)> find = [&](int x) { return parent[x] == x ? x : parent[x] = find(parent[x]); };

int total_weight = 0, edge_count = 0;
for (auto& e : edges) {
    int rootU = find(e.u);
    int rootV = find(e.v);
    if (rootU != rootV) {
        parent[rootU] = rootV;
        total_weight += e.w;
        edge_count++;
        if (edge_count == n - 1) break;
    }
}
```

## 算法对比
Prim：加点法；稠密图；邻接表+优先队列；通过`inMST`判定环。                
Krustal：加边法；稀疏图；并查集+排序；通过并查集`find`判定环。            

## 拓展
1. 最小生成树不唯一，但最小总权值一定是唯一的。
2. 两个算法的区别？
Dijkstra的dist[v]记录的是“源点到v的最短距离”。            
Prim的minDist[v]记录的是“v到生成树集合的最短边权”。        
Dijkstra是dist[u] + w， Prim是直接w。
3. 均支持负边权。        

# 多机调度问题            
## 问题描述            
给定`n`个独立的作业，m台完全相同的机器。第i个作业的处理时间为ti。每个作业不可拆分，每台机器同一时刻只能处理一个作业，每个作业只能在一台机器上处理且一旦开始不能中断。合理分配作业与排序，使得所有机器都完成作业的时间最小。            
NP完全问题，不存在通用的多项式时间最优算法，只有贪心近似算法。            

## 算法思想             
1. 将所有作业按处理时间ti从大到小排序。            
2. 依次取出作业，将其分配给当前最早空闲（当前负载最小）的那台机器。            
3. 重复直到所有作业分配完毕。            
4. 最终的最大完成时间就是所有机器中总负载的最大值。                            

## 代码实现
```c
#include <iostream>
#include <vector>
#include <queue>
#include <algorithm>
#include <functional>

using namespace std;

int multiMachineScheduling(vector<int>& jobs, int m) {
    // 将作业按处理时间从大到小排序
    sort(jobs.begin(), jobs.end(), greater<int>());

    // 小顶堆：存储每台机器的当前负载
    priority_queue<int, vector<int>, greater<int>> pq;
    
    // 初始化 m 台机器，负载均为 0
    for (int i = 0; i < m; i++) {
        pq.push(0);
    }

    // 依次分配作业
    for (int t : jobs) {
        // 取出当前负载最小的机器
        int min_load = pq.top();
        pq.pop();
        
        // 把作业交给这台机器，新负载入堆
        pq.push(min_load + t);
    }

    // 最终堆中最大元素就是所有机器的最大完成时间
    int max_time = 0;
    while (!pq.empty()) {
        max_time = max(max_time, pq.top());
        pq.pop();
    }
    return max_time;
}

int main() {
    vector<int> jobs = {3, 7, 1, 2, 8, 4, 6, 5};
    int m = 3; // 3台机器
    cout << "最大完成时间: " << multiMachineScheduling(jobs, m) << endl;
    return 0;
}
```

## 复杂度分析                
时间复杂度：排序O(n log n)；堆操作每次O(log m)，共n次，所以总复杂度简写为O(n log n) 。                       
空间复杂度：O(m + n)，主要为堆和排序数组。                
