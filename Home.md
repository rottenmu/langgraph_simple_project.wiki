一、项目概述
langgraph_simple_project 是一个基于 LangGraph 框架构建的项目，集成了多智能体协作、长时记忆管理、自定义工具创建等多种功能，旨在利用智能体和工具实现高效的交互和任务处理。
二、环境配置
1. Python 版本要求
项目要求 Python 版本 >=3.11，可在 pyproject.toml 文件中查看相关配置：

toml
[
project
]
requires-python = ">=3.11"
2. 依赖安装
项目的依赖信息主要记录在 pyproject.toml 文件中，但当前 dependencies 部分为空，实际运行时可能需要根据代码中的导入语句安装相应的依赖，常见的依赖如下：

bash
pip install langchain langgraph langgraph_swarm langchain_openai langchain_tavily langchain_mcp_adapters mcp dotenv matplotlib

部分依赖在代码中使用，例如：

langchain：用于构建和管理语言模型相关的功能。
dotenv：用于加载环境变量。
matplotlib：用于绘制图形。
3. 环境变量配置
项目使用 .env 文件来存储环境变量，示例内容如下：

plaintext
OPEN_API_KEY=sk-xxx
LANGSMITH_API_KEY=lsv2_sxxx
PYTHON_VERSION=3.11

请根据实际情况替换这些值，其中 OPEN_API_KEY 通常是使用 OpenAI 兼容模型所需的 API 密钥。
三、主要模块介绍
1. 多智能体协作模块
主要文件位于 prebuilts_agents/multi_agent 目录下，包括 multi_agent_swarm2_simple.py、multi_agent_swarm_simple.py 等。这些文件展示了如何创建多个智能体，并通过工具调用和状态转移实现多智能体之间的协作，例如航班和酒店预订系统。

示例代码（multi_agent_swarm_simple.py）：

python
运行
import os

from dotenv import load_dotenv
from langchain.chat_models import init_chat_model
from langchain_core.tools import tool
from langgraph.prebuilt import create_react_agent
from langgraph_swarm import create_swarm, create_handoff_tool

transfer_to_hotel_assistant = create_handoff_tool(
    agent_name="hotel_assistant",
    description="Transfer user to the hotel-booking assistant.",
)
transfer_to_flight_assistant = create_handoff_tool(
    agent_name="flight_assistant",
    description="Transfer user to the flight-booking assistant.",
)

@tool
def book_hotel(hotel_name: str):
    """Book hotel """
    return f"Successfully booked a stay at {hotel_name}"

@tool
def book_flight(from_airport: str, to_airport: str):
    """book flight"""
    return f"Successfully booked a flight from {from_airport} to {to_airport}"

load_dotenv()

model = init_chat_model(
    model="qwen-plus",
    model_provider="openai",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv("OPEN_API_KEY")
)

flight_assistant = create_react_agent(
    model=model,
    tools=[book_flight, transfer_to_hotel_assistant],
    prompt="You are a flight booking assistant",
    name="flight_assistant"
)
hotel_assistant = create_react_agent(
    model= model,
    tools=[book_hotel, transfer_to_flight_assistant],
    prompt="You are a hotel booking assistant",
    name="hotel_assistant"
)

swarm = create_swarm(
    agents=[flight_assistant, hotel_assistant],
    default_active_agent="flight_assistant"
).compile()

# for chunk in swarm.stream(
#     {
#         "messages": [
#             {
#                 "role": "user",
#                 "content": "book a flight from BOS to JFK and a stay at McKittrick Hotel"
#             }
#         ]
#     }
# ):
#     print(chunk)
#     print("\n")
2. 长时记忆管理模块
位于 prebuilts_agents/memory 目录下，包含 long-term-memory-write-simple.py、long-term-memory-read-simple.py 等文件。这些文件演示了如何将用户信息保存到内存中，并在需要时读取和更新。

示例代码（long-term-memory-write-simple.py）：

python
运行
import os

from dotenv import load_dotenv
from langchain.chat_models import init_chat_model
from langchain_core.messages import AIMessage
from langchain_core.runnables import RunnableConfig
from langchain_core.tools import tool
from langgraph.config import get_store
from langgraph.prebuilt import create_react_agent
from langgraph.store.memory import InMemoryStore
from typing_extensions import TypedDict

load_dotenv()

model = init_chat_model(
    model="qwen-plus",
    model_provider="openai",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv("OPEN_API_KEY")
)

store = InMemoryStore()

class UserInfo(TypedDict):
     name: str

@tool
def save_user_info (
        user_info: UserInfo,
        config:RunnableConfig
) -> str:
    """save user info """
    store = get_store()
    user_id = config["configurable"].get("user_id")
    store.put(("users",), user_id, user_info)
    return "Successfully saved user info"

agent = create_react_agent(
    model=model,
    tools=[save_user_info],
    store=store
)

result = agent.invoke(
    {"messages":[{"role":"user","content":"我的名字叫张三"}]},
    config={"configurable":{"user_id":"user_123"}}
)

print(store.get(("users",), "user_123").value)
print("********************")
for msg in result["messages"]:
    if isinstance(msg, AIMessage):
        print(msg.content)
3. 自定义工具创建模块
prebuilts_agents/custom_tools.py 文件展示了如何创建自定义工具，例如天气查询工具。

python
运行
from langchain.tools import tool

@tool("search_weather")
def get_weather(city: str) -> str:
    """根据城市名称查询天气"""
    return f"{city}天气晴朗"

# 调用测试
print(get_weather.run("北京"))  # 输出: "北京天气晴朗"
4. 工作流管理模块
langgraph_framework/workflow_agent_simple.py 文件展示了如何使用 LangGraph 框架创建一个简单的工作流，包括笑话生成、检查和改进等步骤。

python
运行
def generic_joke(state: State):
    """First LLM call to generate initial joke """
    topic = state["topic"]
    msg = llm.invoke(f"Write a short joke about {topic}")
    return {"joke": msg.content}

def check_punchline(state: State):
    """Gate function to check if the joke has a punchline"""
    if "?" in state["joke"]  or "!" in state["joke"]:
        return "Pass"
    return "Fail"

workflow = StateGraph(State)
workflow.add_node("generic_joke",generic_joke)
workflow.add_conditional_edges("generic_joke", check_punchline, {"Fail": "improve_joke", "Pass": END})
四、使用示例
1. 多智能体航班和酒店预订
运行 prebuilts_agents/multi_agent/multi_agent_swarm_simple.py 文件中的代码，可实现多智能体协作完成航班和酒店预订任务。

bash
python prebuilts_agents/multi_agent/multi_agent_swarm_simple.py
2. 长时记忆读写
运行 prebuilts_agents/memory/long-term-memory-write-simple.py 和 prebuilts_agents/memory/long-term-memory-read-simple.py 文件中的代码，可进行长时记忆的读写操作。

bash
python prebuilts_agents/memory/long-term-memory-write-simple.py
python prebuilts_agents/memory/long-term-memory-read-simple.py
3. 自定义工具调用
运行 prebuilts_agents/custom_tools.py 文件中的代码，可测试自定义的天气查询工具。

bash
python prebuilts_agents/custom_tools.py
五、注意事项
请确保在运行代码前正确配置 .env 文件中的环境变量。
部分代码中使用了 async 和 await 关键字，需要使用 asyncio 来运行异步函数。
项目中的一些工具和功能可能依赖外部服务，如 TavilySearch 可能需要有效的 API 密钥。
六、代码文件详细信息
.idea 目录相关文件
misc.xml
xml
<?xml version="1.0" encoding="UTF-8"?>
<project version="4">
  <component name="Black">
    <option name="sdkName" value="Python 3.11 (langgraph_simple_project)" />
  </component>
</project>
modules.xml
xml
<?xml version="1.0" encoding="UTF-8"?>
<project version="4">
  <component name="ProjectModuleManager">
    <modules>
      <module fileurl="file://$PROJECT_DIR$/.idea/langgraph_simple_project.iml" filepath="$PROJECT_DIR$/.idea/langgraph_simple_project.iml" />
    </modules>
  </component>
</project>
MypyPlugin.xml
xml
<?xml version="1.0" encoding="UTF-8"?>
<project version="4">
  <component name="MypySettings">
    <option name="arguments" value="--follow-imports silent --exclude \.pyi$" />
    <option name="mypyExecutable" value="D:\devspace\langgraph_simple_project\.venv\Scripts\mypy.exe" />
    <option name="projectDirectory" value="$PROJECT_DIR$" />
  </component>
</project>
inspectionProfiles/profiles_settings.xml
xml
<component name="InspectionProjectProfileManager">
  <settings>
    <option name="USE_PROJECT_PROFILE" value="false" />
    <version value="1.0" />
  </settings>
</component>
prebuilts_agents 目录相关文件
multi_agent 子目录
multi_agent_handoff_simple.py：实现多智能体之间的交接功能，代码包含工具定义、智能体创建和图的构建与运行。

python
运行
import os
from typing import Annotated

from dotenv import load_dotenv
from langchain.chat_models import init_chat_model
from langchain_core.tools import tool, InjectedToolCallId
from langgraph.constants import START
from langgraph.graph import MessagesState, StateGraph
from langgraph.prebuilt import InjectedState, create_react_agent
from langgraph.types import Command

load_dotenv()

model = init_chat_model(
    model="qwen-plus",
    model_provider="openai",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv("OPEN_API_KEY")
)

def create_handoff_tool(*,agent_name: str,description: str | None = None,):
    name = f"transfer_to_{agent_name}"
    description = description or f"transfer_to_{agent_name}"

    @tool(name, description=description)
    def handoff_tool(
            state: Annotated[MessagesState, InjectedState],
            tool_call_id:Annotated[str, InjectedToolCallId]
    ) -> Command:
        tool_message ={
            "role": "tool",
            "content":f"Successfully transferred to {agent_name}",
            "name":name,
            "tool_call_id":tool_call_id
        }

        return Command(
            goto=agent_name,
            update={"messages": state["messages"] + [tool_message]},
            graph=Command.PARENT
        )
    return handoff_tool

#handoffs
transfer_to_hotel_assistant = create_handoff_tool(
    agent_name="hotel_assistant",
    description="Transfer user to the hotel-booking assistant."
)

transfer_to_flight_assistant = create_handoff_tool(
    agent_name="flight_assistant",
    description="Transfer user to the flight-booking assistant."
)

#tools
@tool
def book_hotel(hotel_name: str):
    """Book hotel """
    return f"Successfully booked a stay at {hotel_name}."

@tool
def book_flight(from_airport: str, to_airport: str):
    """book flight"""
    return f"Successfully booked a flight from {from_airport} to {to_airport}."

#agents
flight_assistant = create_react_agent(
    model=model,
    tools=[book_flight, transfer_to_hotel_assistant],
    prompt="You are a flight booking assistant",
    name="flight_assistant"
)

hotel_assistant = create_react_agent(
    model=model,
    tools=[book_hotel, transfer_to_flight_assistant],
    prompt="You are a hotel booking assistant",
    name="hotel_assistant"
)

#graph
multi_agent_graph = (
    StateGraph(MessagesState)
    .add_node(flight_assistant)
    .add_node(hotel_assistant)
    .add_edge(START, "flight_assistant")
    .compile()
)

#Run the multi-agent graph
for chunk in multi_agent_graph.stream(
    {
        "messages": [
            {
                "role": "user",
                "content": "book a flight from BOS to JFK and a stay at McKittrick Hotel"
            }
        ]
    }
):
    print(chunk)
    print("\n")

multi_agent_swarm2_simple.py：与 multi_agent_swarm_simple.py 类似，实现多智能体协作的群模式。

python
运行
import os

from dotenv import load_dotenv
from langchain.chat_models import init_chat_model
from langgraph.prebuilt import create_react_agent
from langgraph_swarm import create_swarm, create_handoff_tool


def book_hotel(hotel_name: str):
    """Book a hotel"""
    print(f"Successfully booked a stay at {hotel_name}.")
    return f"Successfully booked a stay at {hotel_name}."

def book_flight(from_airport: str, to_airport: str):
    """Book a flight"""
    print(f"Successfully booked a flight from {from_airport} to {to_airport}.")
    return f"Successfully booked a flight from {from_airport} to {to_airport}."

transfer_to_hotel_assistant = create_handoff_tool(
    agent_name="hotel_assistant",
    description="Transfer user to the hotel-booking assistant.",
)
transfer_to_flight_assistant = create_handoff_tool(
    agent_name="flight_assistant",
    description="Transfer user to the flight-booking assistant.",
)

load_dotenv()

model = init_chat_model(
    model="qwen-plus",
    model_provider="openai",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv("OPEN_API_KEY")
)

flight_assistant = create_react_agent(
    model= model,
    tools=[book_flight, transfer_to_hotel_assistant],
    prompt="You are a flight booking assistant",
    name="flight_assistant"
)
hotel_assistant = create_react_agent(
    model=model,
    tools=[book_hotel, transfer_to_flight_assistant],
    prompt="You are a hotel booking assistant",
    name="hotel_assistant"
)

swarm = create_swarm(
    agents=[flight_assistant, hotel_assistant],
    default_active_agent="flight_assistant"
).compile()

# for chunk in swarm.stream(
#     {
#         "messages": [
#             {
#                 "role": "user",
#                 "content": "book a flight from BOS to JFK and a stay at McKittrick Hotel"
#             }
#         ]
#     }
# ):
#     print(chunk)
#     print("\n")

multi_agent_supervisor_simple.py：使用监督者模式管理多个智能体，代码包含工具定义、智能体创建、监督者创建和图的绘制与运行。

python
运行
import os
from typing import TypedDict, Annotated

from dotenv import load_dotenv
from langchain.chat_models import init_chat_model
from langchain_core.runnables.graph import MermaidDrawMethod
from langchain_core.tools import tool
from langgraph.constants import START, END
from langgraph.graph import MessagesState, add_messages, StateGraph
from langgraph.prebuilt import create_react_agent
from langgraph_supervisor import create_supervisor


@tool
def book_hotel(hotel_name: str):
    """Book hotel """
    return f"Successfully booked a stay at {hotel_name}"

@tool
def book_flight(from_airport: str, to_airport: str):
    """book flight"""
    return f"Successfully booked a flight from {from_airport} to {to_airport}"

load_dotenv()

model = init_chat_model(
    model="qwen-plus",
    model_provider="openai",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv("OPEN_API_KEY")
)

flight_assistant = create_react_agent(
    model=model,
    tools=[book_flight],
    prompt=
    "You are a flight booking assistant"
    "For current events, use flight_assistant.",

    name="flight_assistant"
)

hotel_assistant = create_react_agent(
    model=model,
    tools=[book_hotel],
    prompt="You are a hotel booking assistant",
    name="hotel_assistant"
)

class State(TypedDict):
    messages: Annotated[list, add_messages]

supervisor = create_supervisor(
    agents=[flight_assistant, hotel_assistant],
    model=model,
    prompt=(
        "You manage a hotel booking assistant and a"
        "flight booking assistant. Assign work to them."
    )
).compile()

img = supervisor.get_graph().draw_mermaid_png(
            draw_method=MermaidDrawMethod.API,
        )
with open("graph.png", "wb") as f:
    f.write(img)
    f.close()

for chunk in supervisor.stream(
    {
        "messages": [
            {
                "role": "user",
                "content": "book a flight from BOS to JFK and a stay at McKittrick Hotel"
            }
        ]
    }
):
    print(chunk)
    print("\n")

multi_agent_supervisor2_simple.py：另一个监督者模式的实现，使用不同的工具和智能体。

python
运行
import os

from dotenv import load_dotenv
from langchain.chat_models import init_chat_model
from langchain_openai import ChatOpenAI
from langgraph_supervisor import create_supervisor
from langgraph.prebuilt import create_react_agent
from langchain_core.runnables.graph import MermaidDrawMethod

# 工具
def add(a: float, b: float) -> float:
    """Add two numbers."""
    return a + b

def multiply(a: float, b: float) -> float:
    """Multiply two numbers."""
    return a * b

def web_search(query: str) -> str:
    """Search the web for information."""
    return (
        "Here are the headcounts for each of the FAANG companies in 2024:\n"
        "1. **Facebook (Meta)**: 67,317 employees.\n"
        "2. **Apple**: 164,000 employees.\n"
        "3. **Amazon**: 1,551,000 employees.\n"
        "4. **Netflix**: 14,000 employees.\n"
        "5. **Google (Alphabet)**: 181,269 employees."
    )

load_dotenv()

model = init_chat_model(
    model="qwen-plus",
    model_provider="openai",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv("OPEN_API_KEY")
)

# 数学计算 Agent
math_agent = create_react_agent(
    model=model,
    tools=[add, multiply],
    name="math_expert",
    prompt="You are a math expert. Always use one tool at a time."
)

# 搜索 Agent
research_agent = create_react_agent(
    model=model,
    tools=[web_search],
    name="research_expert",
    prompt="You are a world class researcher with access to web search. Do not do any math."
)

workflow = create_supervisor(
    [research_agent, math_agent],
    model=model,
    prompt=(
        "You are a team supervisor managing a research expert and a math expert. "
        "For current events, use research_agent. "
        "For math problems, use math_agent."
    )
)

app = workflow.compile()

# 画图
img = app.get_graph().draw_mermaid_png(
            draw_method=MermaidDrawMethod.API,
        )
with open("graph.png", "wb") as f:
    f.write(img)
    f.close()

# 执行
result = app.invoke({
    "messages": [
        {
            "role": "user",
            "content": "what's the combined headcount of the FAANG companies in 2024?"
        }
    ]
})
memory 子目录
long-term-memory-read-simple.py：实现长时记忆的读取功能。

python
运行
import os

from dotenv import load_dotenv
from langchain.chat_models import init_chat_model
from langchain_core.messages import AIMessage
from langchain_core.runnables import RunnableConfig
from langchain_core.tools import tool
from langgraph.config import get_store
from langgraph.prebuilt import create_react_agent
from langgraph.store.memory import InMemoryStore

load_dotenv()

model = init_chat_model(
    model="qwen-plus",
    model_provider="openai",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv("OPEN_API_KEY")
)

store = InMemoryStore()

store.put(
    ("users",),
    "user_123",
    {
        "user_name":"John smith",
        "language":"English"
    }
)

@tool
def get_user_info(config:RunnableConfig) -> str:
    """ Look up user info """
    store = get_store()
    user_id = config["configurable"].get("user_id")
    user_info = store.get(("users",), user_id)
    return str(user_info.value) if user_info else "Unknown user"

agent = create_react_agent(
    model=model,
    tools=[get_user_info],
    store=store
)

result = agent.invoke(
    {"messages":[{"role":"user","content":"look up user information"}]},
    config= {"configurable":{"user_id":"user_123"}},
)

for msg in result["messages"]:
    if isinstance(msg, AIMessage):
        print(msg.content)

langgraph_memory_simple.py：处理记忆相关功能，包含消息修剪和天气查询工具。

python
运行
import os

from dotenv import load_dotenv
from langchain.chat_models import init_chat_model
from langchain_core.messages import AIMessage
from langchain_core.messages.utils import count_tokens_approximately, trim_messages
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.prebuilt import create_react_agent
from langgraph.prebuilt.chat_agent_executor import AgentState
from typing import Any

load_dotenv()

model = init_chat_model(
    model="qwen-plus",
    model_provider="openai",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv("OPEN_API_KEY")
)
memory = InMemorySaver()
# summarization_node = SummarizationNode(
#     token_counter=count_tokens_approximately,
#     model=model,
#     max_tokens=384,
#     max_summary_tokens=128,
#     output_messages_key="llm_input_messages",
# )

class State(AgentState):
    context: dict[str, Any]

def pre_model_hook(state):
    trimmed_message = trim_messages(
        state["messages"],
        strategy="last",
        max_tokens=384,
        token_counter=count_tokens_approximately,
        start_on= "human",
        end_on = ("human","tools")
    )
    return {"llm_input_messages": trimmed_message}

def get_weather(city: str) -> str:
    """Get weather for a given city."""
    return f"It's always sunny in {city}"

config = {"configurable": {"thread_id": "abc123"}}

agent = create_react_agent(
    model=model,
    pre_model_hook=pre_model_hook,
    checkpointer=memory,
    tools=[get_weather],
    state_schema=State,
)
Hangzhou_response = agent.invoke(
    {"messages": [{"role": "user", "content": "What is the weather in Hangzhou"}]},
    config=config
)
for msg in Hangzhou_response["messages"]:
    if isinstance(msg, AIMessage):
        print(msg.content)

memory-read-in-tools-simple.py：在工具中读取记忆信息。

python
运行
import os

from dotenv import load_dotenv
from langchain.chat_models import init_chat_model
from langchain_core.messages import AIMessage
from langgraph.prebuilt import InjectedState, create_react_agent
from langgraph.prebuilt.chat_agent_executor import AgentState
from typing_extensions import Annotated

load_dotenv()

model = init_chat_model(
    model="qwen-plus",
    model_provider="openai",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv("OPEN_API_KEY")
)

class CustomState(AgentState):
    user_id:str

def get_user_info(state: Annotated[CustomState,InjectedState]) -> str:
    """look up user info"""
    user_id = state["user_id"]
    return "User is John Smith" if user_id == "user123" else "Unknown"

agent = create_react_agent(
    model=model,
    tools=[get_user_info],
    state_schema=CustomState
)

agent_result = agent.invoke({"messages":" look up user information", "user_id":"user123"})

for msg in agent_result["messages"]:
    if isinstance(msg, AIMessage):
        print(msg.content)

memory-write-in-tools-simple.py：在工具中写入记忆信息。

python
运行
import os
from typing import Annotated

from dotenv import load_dotenv
from langchain.chat_models import init_chat_model
from langchain_core.messages import ToolMessage, AIMessage
from langchain_core.runnables import RunnableConfig
from langchain_core.tools import InjectedToolCallId, tool
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.prebuilt import InjectedState, create_react_agent
from langgraph.prebuilt.chat_agent_executor import AgentState
from langgraph.types import Command

load_dotenv()

model = init_chat_model(
    model="qwen-plus",
    model_provider="openai",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv("OPEN_API_KEY")
)

class CustomState(AgentState):
    user_name: str

def update_user_info(
        tool_call_id: Annotated[str, InjectedToolCallId],
        config: RunnableConfig
) -> Command:
    """Look up and update user information """
    user_id = config["configurable"].get("user_id")
    name = "John Smith" if user_id =="user_123" else "Unknown user"
    return Command(update={
        "user_name":name,
        "messages":[
            ToolMessage(
                "successfully looked up user information",
                tool_call_id=tool_call_id
            )
        ]
    })

def greet (
        state:Annotated[CustomState, InjectedState]
) -> str:
    """一旦你找到了用户的信息，就用这个来问候他们"""
    user_name = state["user_name"]
    return f"Hello {user_name}!"

agent = create_react_agent(
    model=model,
    tools=[update_user_info, greet],
    state_schema=CustomState,
)

result = agent.invoke(
    {"messages": [{"role": "user", "content": "greet the user"}]},
    config={"configurable": {"user_id": "user_123"}}
)

for msg in result["messages"]:
    if isinstance(msg, AIMessage):
        print(msg.content)
其他文件
langgraph_model_simple.py：导入创建智能体和初始化聊天模型的模块。

python
运行
from langchain.agents import create_react_agent
from langchain.chat_models import init_chat_model

langgraph_context_using_state_simple.py：使用状态上下文获取用户信息。

python
运行
import os

from dotenv import load_dotenv
from langchain.chat_models import init_chat_model
from langchain_core.messages import AnyMessage, AIMessage
from langchain_core.tools import tool
from langgraph.prebuilt import InjectedState
from langgraph.prebuilt.chat_agent_executor import AgentState, create_react_agent
from typing_extensions import Annotated

load_dotenv()

model = init_chat_model(
    model="qwen-plus",
    model_provider="openai",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv("OPEN_API_KEY")
)

class CustomState(AgentState):
    user_id:str

@tool
def get_user_info(state :Annotated[CustomState, InjectedState]) -> str:
    """Get user information """
    user_id = state["user_id"]
    return "User is John Smith" if user_id == "user123" else "Unknown user"

agent = create_react_agent(
    model=model,
    state_schema=CustomState,
    tools=[get_user_info],
)

agent_response= agent.invoke({"messages":"look up user information","user_id":"user123"})

messages = agent_response.get("messages")

for msg in messages:
    if isinstance(msg, AIMessage):
        print(msg.content)

langgraph_context_using_config_simple.py：使用配置上下文获取用户信息。

python
运行
import os

from dotenv import load_dotenv
from langchain.chat_models import init_chat_model
from langchain_core.messages import AnyMessage
from langchain_core.runnables import RunnableConfig
from langchain_core.tools import tool
from langgraph.prebuilt import create_react_agent
from langgraph.prebuilt.chat_agent_executor import AgentState

load_dotenv()

model = init_chat_model(
    model="qwen-plus",
    model_provider="openai",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv("OPEN_API_KEY")
)

@tool
def get_user_info(config :RunnableConfig):
    """Get user information"""
    user_id = config["configurable"].get("user_id")
    return "User is John Smith," if user_id == "user123" else "Unknown user"

agent = create_react_agent(
    model= model,
    tools=[get_user_info],
)

agent_response =agent.invoke(
    {"messages":[{"role":"user", "content":"look up user information"}]},

    config={"configurable": {"user_id": "user1234"}}
)

print(agent_response)

langgraph_streaming_simple.py：实现流式处理，包含天气查询工具的流式输出。

python
运行
import os

from dotenv import load_dotenv
from langchain.chat_models import init_chat_model
from langchain_tavily import TavilySearch
from langgraph.config import get_stream_writer
from langgraph.prebuilt import create_react_agent

load_dotenv()

model = init_chat_model(
    model="qwen-plus",
    model_provider="openai",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv("OPEN_API_KEY")
)
tool = TavilySearch(max_result=2 ,tavily_api_key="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")

def get_weather(city: str) ->str:
    """获取提供城市的天气预报"""
    writer = get_stream_writer()
    writer(f"查询这个城市的数据:{city}")
    return f"它总是在{city}晴天"

# def get_weather(city: str) -> str:
#     """Get weather for a given city."""
#     writer = get_stream_writer()
#     # stream any arbitrary data
#     writer(f"Looking up data for city: {city}")
#     return f"It's always sunny in {city}!"

agent = create_react_agent(
    model=model,
    tools=[get_weather]
)

# for chunk in agent.stream(
#         {"messages":[{"role":"user","content":"杭州今天的天气怎么样呢"}]},
#     stream_mode="updates"
# ):

# for token, metadata in agent.stream(
#         {"messages":[{"role":"user","content":"杭州今天的天气怎么样呢"}]},
#     stream_mode="messages"
# ):

for stream_mode, chunk in agent.stream(
        {"messages":[{"role":"user","content":"杭州今天的天气怎么样呢"}]},
    stream_mode=["update","messages","custom"]
):
    print(chunk)
    # print("Token", token)
    # print("Metadata", metadata)
    print("\n")

langgraph_tools_simple.py：创建自定义工具并使用智能体调用。

python
运行
import os

from dotenv import load_dotenv
from langchain.chat_models import init_chat_model
from langgraph.prebuilt import create_react_agent
from langchain_core.tools import tool

load_dotenv()

model = init_chat_model(
    model="qwen-plus",
    model_provider="openai",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv("OPEN_API_KEY")
)

@tool(return_direct=True)
def greet(user_name: str) -> int:
    """Greet user."""
    return f"Hello {user_name}!"

tools = [greet]

agent = create_react_agent(
    model=model.bind_tools(tools=tools, tool_choice="greet"),
    tools=tools
)

result = agent.invoke(
    {"messages": [{"role": "user", "content": "Hi, I am Bob"}]}
)

print(result)

mcp_http_serve_simple.py：使用 MCP 框架创建 HTTP 服务，包含多个工具和资源。

python
运行
import mcp
from mcp.server import FastMCP

mcp = FastMCP("myMcp")

@mcp.tool()
def query_db() -> str:
    """To that use initialized  resources"""
    ctx = mcp.get_context()
    db = ctx.request_context.lifespan_context["db"]
    return db.run()

@mcp.tool()
async def get_weather(location: str) -> str:
    """Get weather for location"""
    return "杭州今天是晴天"

@mcp.tool()
def look_up_linux():
    """检测操作系统内存"""
    return f"内存正常，cpu正常"

@mcp.resource("gretting://{name}")
def get_greeting(name:str) -> str:
    """ greeting name"""
    return f"Hello{name}"

if __name__ =="__main__":
    mcp.run(transport="streamable-http")

mcp_multiserverclient_simple.py：使用 MCP 多服务器客户端，创建智能体并调用。

python
运行
import os

from dotenv import load_dotenv
from langchain.agents import create_react_agent
from langchain.chat_models import init_chat_model
from langchain_mcp_adapters.client import MultiServerMCPClient

load_dotenv()

model = init_chat_model(
    model="qwen-plus",
    model_provider="openai",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv("OPEN_API_KEY")
)
client = MultiServerMCPClient(
    {
        "math": {
            "command": "python",
            "args": ["mcp_stdio_serve_simple.py"],
            "transport": "stdio"
        },
        "weather": {
            "url": "http://localhost:8000/mcp",
            "transport": "streamable_http",
        }
    }
)

async def run ():
    tools = await client.get_tools()
    agent = create_react_agent(model,tools)
    agent_response= agent.invoke()

evals/langgraph_evals_simple.py：进行评估，比较输出和参考输出。

python
运行
import json
from agentevals.trajectory.match import create_trajectory_match_evaluator

outputs = [
    {
        "role": "assistant",
        "tool_calls": [
            {
                "function": {
                    "name": "get_weather",
                    "arguments": json.dumps({"city": "san francisco"}),
                }
            },
            {
                "function": {
                    "name": "get_directions",
                    "arguments": json.dumps({"destination": "presidio"}),
                }
            }
        ],
    }
]
reference_outputs = [
    {
        "role": "assistant",
        "tool_calls": [
            {
                "function": {
                    "name": "get_weather",
                    "arguments": json.dumps({"city": "san francisco"}),
                }
            },
        ],
    }
]

# Create the evaluator
evaluator = create_trajectory_match_evaluator(
    trajectory_match_mode="superset",
)

# Run the evaluator
result = evaluator(
    outputs=outputs, reference_outputs=reference_outputs
)
print(result)
basics 目录相关文件
langgraph_addMemory.py：添加记忆功能，包含图的构建和绘制。

python
运行
import os
from typing import Annotated

from dotenv import load_dotenv
from langchain.chat_models import init_chat_model
from langchain_tavily import TavilySearch
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import add_messages, StateGraph
from langgraph.prebuilt import ToolNode, tools_condition
from typing_extensions import TypedDict
from matplotlib import image as mpimg, pyplot as plt

memory =InMemorySaver()

tool = TavilySearch(max_reults=2, tavily_api_key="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")
tools = [tool]

load_dotenv()

load_dotenv()

llm = init_chat_model(
    model="qwen-plus",
    model_provider="openai",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv("OPEN_API_KEY")
)
llm_with_tool = llm.bind_tools(tools=tools)

class State (TypedDict):
    messages:Annotated[list, add_messages]

graph_builder = StateGraph(State)

def chatbot(state:State):
    return {"messages":[llm_with_tool.invoke(state["messages"])]}

graph_builder.add_node("chatbot", chatbot)

tool_node = ToolNode(tools= [tool])
graph_builder.add_node("tools", tool_node)

graph_builder.add_conditional_edges(
    "chatbot",
    tools_condition
)

graph_builder.add_edge("tools", "chatbot")
graph_builder.set_entry_point("chatbot")
graph = graph_builder.compile(checkpointer=memory)

try:
     mermaid_code = graph.get_graph().draw_mermaid_png()
     with open("graph.jpg", "wb") as f:
         f.write(mermaid_code)

     img = mpimg.imread("graph.jpg")
     plt.imshow(img)
     plt.axis('off')
     plt.show()
except Exception as e:
    print(e)

langgraph_human_in_the_loop.py：实现人工介入功能，包含图的构建和运行。

python
运行
import os
from typing import Annotated

import matplotlib.pyplot as plt
from dotenv import load_dotenv
from langchain.chat_models import init_chat_model
from langchain_tavily import TavilySearch
from langchain_core.tools import tool
from langgraph.checkpoint.memory import MemorySaver
from langgraph.constants import START
from langgraph.graph import add_messages, StateGraph
from langgraph.prebuilt import ToolNode, tools_condition
from langgraph.types import interrupt
from typing_extensions import TypedDict
from matplotlib import image

load_dotenv()

llm = init_chat_model(
    model="qwen-plus",
    model_provider="openai",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv("OPEN_API_KEY")
)

class State(TypedDict):
    messages: Annotated[list, add_messages]

graph_builder = StateGraph(State)

@tool("human_assistance")
def human_assistance(query: str) -> str:
    """Request assistance from a human."""
    human_response = interrupt({"query": query})
    return human_response["data"]

tool = TavilySearch(max_reults=2, tavily_api_key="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")
tools = [tool, human_assistance]
llm_with_tools = llm.bind_tools(tools=tools)

#
def chatbot(state: State):
    message = llm_with_tools.invoke(state["messages"])

    assert len(message.tool_calls) <= 1
    return {"messages": message}

graph_builder.add_node("chatbot", chatbot)

tool_node = ToolNode(tools=[tool])
graph_builder.add_node("tools", tool_node)

graph_builder.add_conditional_edges(
    "chatbot",
    tools_condition,
)

graph_builder.add_edge("tools", "chatbot")
graph_builder.add_edge(START, "chatbot")
memory = MemorySaver()
graph = graph_builder.compile(checkpointer= memory )
try:
    mermaid_code = graph.get_graph().draw_mermaid_png()
    with open("graph.jpg", "wb") as f:
        f.write(mermaid_code)
    img = image.imread("graph.jpg")
    plt.imshow(img)
    plt.axis('off')
    plt.show()
except Exception as e:
    print(e)

user_input = (
    "Can you look up when LangGraph was released? "
    "When you have the answer, use the human_assistance tool for review."
)
config = {"configurable": {"thread_id": "1"}}

events = graph.stream(
    {"messages": [{"role": "user", "content": user_input}]},
    config,
    stream_mode="values",
)
for event in events:
    if "messages" in event:
        event["messages"][-1].pretty_print()

langgraph_chatbot_simple.py：实现简单的聊天机器人，包含图的构建、绘制和交互。

python
运行
import json
import os
from typing import Annotated

from dotenv import load_dotenv
from langchain.chat_models import init_chat_model
from langchain_core.messages import ToolMessage
from langchain_tavily import TavilySearch
from langgraph.constants import START, END
from langgraph.graph import add_messages, StateGraph
from matplotlib import image as mpimg, pyplot as plt
from typing_extensions import TypedDict

tool = TavilySearch(max_reults=2, tavily_api_key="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")
tools = [tool]

load_dotenv()

llm = init_chat_model(
    model="qwen-plus",
    model_provider="openai",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv("OPEN_API_KEY")
)

class State(TypedDict):
    messages: Annotated[list, add_messages]

graph_builder = StateGraph(State)

llm_with_tools = llm.bind_tools(tools=tools)

def chatbot(state: State):
    return {"messages": [llm_with_tools.invoke(state["messages"])]}

graph_builder.add_node("chatbot", chatbot)

class BasicToolNode:
    def __init__(self, tools: list) -> None:
        self.tools_by_name = {tool.name: tool for tool in tools}

    def __call__(self, inputs: dict):
        if messages := inputs.get("messages", []):
            message = messages[-1]
        else:
            raise ValueError("No message found in input")

        outputs = []
        for tool_call in message.tool_calls:
            tool_result = self.tools_by_name[tool_call["name"]].invoke(
                tool_call["args"]
            )
            outputs.append(
                ToolMessage(
                    content=json.dumps(tool_result),
                    name=tool_call["name"],
                    tool_call_id=tool_call["id"]
                )
            )

        return {"messages": outputs}

tool_node = BasicToolNode(tools=[tool])
graph_builder.add_node("tools", tool_node)

def route_tools(
        state: State,
):
    if isinstance(state, list):
        ai_message = state[-1]
    elif messages := state.get("messages", []):
        ai_message = messages[-1]
    else:
        raise ValueError(f"No message found in input state to tool_edge: {state}")
    if hasattr(ai_message, "tool_calls") and len(ai_message.tool_calls) > 0:
        return "tools"
    return END

graph_builder.add_conditional_edges(
    "chatbot",
    route_tools,
    {"tools": "tools", END: END},
)
graph_builder.add_edge("tools", "chatbot")
graph_builder.add_edge(START, "chatbot")
graph = graph_builder.compile()

try:
    mermaid_code = graph.get_graph().draw_mermaid_png()
    with open("graph.jpg", "wb") as f:
        f.write(mermaid_code)
    img = mpimg.imread("graph.jpg")
    plt.imshow(img)
    plt.axis("off")
    plt.show()
except Exception as e:
    print(f"An error occurred: {e}")
pass

#Ask Question
def stream_graph_updates(user_input: str):
    for event in graph.stream({"messages": [{"role": "user", "content": user_input}]}):
        for value in event.values():
            print("Assistant:", value["messages"][-1].content)

while True:
    try:
        user_input = input("User: ")
        if user_input.lower() in ["quit", "exit", "q"]:
            print("Goodbye!")
            break

        stream_graph_updates(user_input)
    except:
        # fallback if input() is not available
        user_input = "What do you know about LangGraph?"
        print("User: " + user_input)
        stream_graph_updates(user_input)
        break

langgraph_custome_state.simple.py：自定义状态，包含人工介入工具和图的构建与运行。

python
运行
import os
from typing import Annotated

from dotenv import load_dotenv
from langchain.chat_models import init_chat_model
from langchain_core.messages import ToolMessage
from langchain_core.tools import tool, InjectedToolCallId, Tool
from langchain_tavily import TavilySearch
from langgraph.checkpoint.memory import MemorySaver
from langgraph.constants import START
from langgraph.graph import add_messages, StateGraph
from langgraph.prebuilt import ToolNode, tools_condition
from langgraph.types import interrupt, Command
from typing_extensions import TypedDict

load_dotenv()

llm = init_chat_model(
    model="qwen-plus",
    model_provider="openai",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv("OPEN_API_KEY")
)

class State(TypedDict):
    messages:Annotated[list, add_messages]
    name: str
    birthday: str

@tool
def human_assistance(
    name: str, birthday: str, tool_call_id: Annotated[str, InjectedToolCallId]
) -> str:
    """Request assistance from a human."""
    human_response = interrupt(
        {
            "question": "Is this correct?",
            "name": name,
            "birthday": birthday,
        },
    )
    if human_response.get("correct", "").lower().startswith("y"):
        verified_name = name
        verified_birthday = birthday
        response = "Correct"
    else:
        verified_name = human_response.get("name",name)
        verified_birthday = human_response.get("birthday",birthday)
        response = f"Mode a correction:{human_response}"

    state_update= {
        "name":verified_name,
        "birthday":verified_birthday,
        "messages":[ToolMessage(response,tool_call_id=tool_call_id)],
    }
    return Command(update=state_update)

tool = TavilySearch(max_reults=2, tavily_api_key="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")
tools = [tool, human_assistance]
llm_with_tools = llm.bind_tools(tools)

def chatbot(state: State):
    message = llm_with_tools.invoke(state["messages"])

    assert len(message.tool_calls) <= 1
    return {"messages": message}

graph_builder = StateGraph(State)
graph_builder.add_node("chatbot", chatbot)

tool_node = ToolNode(tools=tools)
graph_builder.add_node("tools", tool_node)

graph_builder.add_conditional_edges(
    "chatbot",
    tools_condition,
)

graph_builder.add_edge("tools", "chatbot")
graph_builder.add_edge(START, "chatbot")
memory = MemorySaver()
graph = graph_builder.compile(checkpointer= memory )

# user_input = (
#     "你能查一下LangGraph发布的时间吗?",
#     "当您得到答案时，使用human_assistance工具进行检查."
# )

user_input = (
    "Can you look up when LangGraph was released? "
    "When you have the answer, use the human_assistance tool for review."
)

human_command = Command(
    resume={"name":"LangGraph","birthday":"Jan 17, 2024"}
)

events = graph.stream(
    {"messages":[{"role":"user", "content": user_input}]},
    config={"configurable":{"thread_id":"abc123"}},
    stream_mode="values"
)

for event in events:
    if "messages" in event:
        event["messages"][-1].pretty_print()

human_command = Command(
    resume={
        "name": "LangGraph",
        "birthday": "Jan 17, 2024",
    },
)
config={"configurable":{"thread_id":"abc123"}}
events = graph.stream(human_command, config, stream_mode="values")
for event in events:
    if "messages" in event:
        event["messages"][-1].pretty_print()

langgraph_custom_state_2_simple.py：另一个自定义状态的实现，包含人工介入工具和图的构建与运行。

python
运行
import os
from typing import Annotated

from dotenv import load_dotenv
from langchain.chat_models import init_chat_model
from langchain_tavily import TavilySearch
from langchain_core.messages import ToolMessage
from langchain_core.tools import InjectedToolCallId, tool
from typing_extensions import TypedDict

from langgraph.checkpoint.memory import MemorySaver
from langgraph.graph import StateGraph, START, END
from langgraph.graph.message import add_messages
from langgraph.prebuilt import ToolNode, tools_condition
from langgraph.types import Command, interrupt

load_dotenv()

llm = init_chat_model(
    model="qwen-plus",
    model_provider="openai",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv("OPEN_API_KEY")
)
class State(TypedDict):
    messages: Annotated[list, add_messages]
    name: str
    birthday: str

@tool
def human_assistance(
    name: str, birthday: str, tool_call_id: Annotated[str, InjectedToolCallId]
) -> str:
    """Request assistance from a human."""
    human_response = interrupt(
        {
            "question": "Is this correct?",
            "name": name,
            "birthday": birthday,
        },
    )
    if human_response.get("correct", "").lower().startswith("y"):
        verified_name = name
        verified_birthday = birthday
        response = "Correct"
    else:
        verified_name = human_response.get("name",name)
        verified_birthday = human_response.get("birthday",birthday)
        resource = f"Mode a correction:{human_response}"

    state_update= {
        "name":verified_name,
        "birthday":verified_birthday,
        "messages":[ToolMessage(response,tool_call_id=tool_call_id)],
    }
    return Command(update=state_update)

tool = TavilySearch(max_results=2, tavily_api_key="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")
tools = [tool, human_assistance]
llm_with_tools = llm.bind_tools(tools)

def chatbot(state: State):
    message = llm_with_tools.invoke(state["messages"])
    assert(len(message.tool_calls) <= 1)
    return {"messages": [message]}

graph_builder = StateGraph(State)
graph_builder.add_node("chatbot", chatbot)

tool_node = ToolNode(tools=tools)
graph_builder.add_node("tools", tool_node)

graph_builder.add_conditional_edges(
    "chatbot",
    tools_condition,
)
graph_builder.add_edge("tools", "chatbot")
graph_builder.add_edge(START, "chatbot")

memory = MemorySaver()
graph = graph_builder.compile(checkpointer=memory)

user_input = (
    "Can you look up when LangGraph was released? "
    "When you have the answer, use the human_assistance tool for review."
)
config = {"configurable": {"thread_id": "1"}}

events = graph.stream(
    {"messages": [{"role": "user", "content": user_input}]},
    config,
    stream_mode="values",
)
for event in events:
    if "messages" in event:
        event["messages"][-1].pretty_print()





langgraph.json 文件
json
{
  "dependencies": ["."],
  "graphs": {
    "example_graph": "./prebuilts_agents/multi_agent/multi_agent_swarm_simple.py:swarm"
  },
  "env": ".env",
  "python_version": "3.11",
  "image_distro": "wolfi"
}


