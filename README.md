校園生活輔助 Line Bot ——失物招領系統

專案簡介

本專案為針對東吳大學校園開發的自動化行政輔助工具，透過 Line Messaging API 與 Hugging Face Spaces 雲端平台的深度整合，建構一套即時化的失物招領系統。學生可直接透過常用的通訊軟體完成失物登記與檢索，旨在透過數位化手段提升校園遺失物認領效率，並有效減輕校方行政單位的管理負擔。

開發動機

傳統校園的失物處理流程高度依賴實體公告欄、零散的社群貼文或人工臨櫃詢問，不僅資訊傳遞存在時差，搜尋效率亦十分低落。
觀察到此痛點後，我決定利用 Line 在台灣的高普及率，開發一個具備「即時回報」與「結構化查詢」功能的平台，將原本耗時的人工流程轉化為自動化的數位服務，優化校園行政資源的配置。

失物招領系統（主要系統）功能

*高可用性雲端部署：負責將系統部署至 Hugging Face Spaces 伺服器，確保系統具備 24/7 全天候運作能力，提供使用者穩定的存取環境。

*自動化回報工作流：整合 Line 圖文訊息功能，使用者僅需上傳照片與地點，系統即自動將數據串接至後端資料庫。

*結構化查詢介面：設計精確的資料檢索邏輯，讓遺失者能透過關鍵條件快速比對資料庫紀錄，大幅縮短尋回物品的時間

其他功能（團隊協助）

*東吳校園地圖：查詢要找的校園地點，機器人會指引路線

*老師&科系推薦：查詢想選修的課程，網站會給予該課程的Dcard文章

*校園活動資訊：查詢想要的活動，會得到活動詳細資訊

*聊天室：可以進行課業的交流，活動資訊的交流，以及社團內的溝通及張貼社團公告

*校園公車：能了解目前各個公⾞的位置與時間

使用技術

*程式語言：Python (核心後端邏輯開發與多端 API 整合)。

*通訊平台：Line Messaging API (打造直覺式的使用者互動界面)。

*雲端環境：Hugging Face Spaces (利用其 PaaS 資源實現輕量化、高效能的服務代管)。

*資料儲存：SQLite (實現失物紀錄、時間戳記與地理位置的結構化持久存儲)。

*環境管理：Docker (透過容器化技術封裝開發環境，確保系統具備跨平台的部署穩定性)。


Campus Life Assistant Line Bot — Lost & Found System

Project Introduction

This project is an automated administrative tool tailored for the Soochow University campus. By integrating the Line Messaging API with the Hugging Face Spaces cloud platform, it establishes a real-time lost and found system. Students can register and retrieve lost items through their preferred messaging app. The project aims to digitize campus operations, enhance recovery efficiency, and significantly reduce the administrative burden on university offices.

Motivation

Traditional campus lost and found processes rely heavily on physical bulletin boards, fragmented social media posts, or in-person inquiries, leading to delayed information and low search efficiency. Recognizing these pain points, I leveraged the high penetration rate of Line in Taiwan to develop a platform featuring real-time reporting and structured querying. This transformation of a time-consuming manual process into an automated digital service optimizes the allocation of campus administrative resources.

Core Functionality: Lost & Found Management System (Primary Responsibility)

*High-Availability Cloud Deployment: Responsible for deploying the system on Hugging Face Spaces, ensuring 24/7 operational capability and providing users with a stable access environment.

*Automated Reporting Workflow: Integrated Line's rich messaging features, allowing users to upload photos and locations seamlessly. The system then automatically bridges this data to the back-end database.

*Structured Query Interface: Designed precise data retrieval logic, enabling owners to quickly match records against specific criteria, drastically reducing the time required to recover lost items.

Additional Modules (Team-Assisted)

*Campus Navigation: Real-time location search and route guidance for Soochow University. 

*Academic & Department Recommendations: Provides direct access to Dcard course evaluations and departmental insights.

*Campus Events Hub: A centralized portal for detailed information on upcoming campus events.

*Interactive Community Hub: Facilitates student communication for assignments, club announcements, and campus networking.

*Real-time Campus Shuttle Tracker: Allows users to monitor the live location and estimated arrival time of school buses.

Tech Stack

Programming Language: Python (Core back-end logic and multi-API integration).

Messaging Platform: Line Messaging API (For creating an intuitive and interactive user interface).

Cloud Environment: Hugging Face Spaces (Utilizing PaaS resources for lightweight, high-performance service hosting).

Data Storage: SQLite (For structured persistent storage of lost item records, timestamps, and geolocation data).

Environment Management: Docker (Containerization to encapsulate the development environment, ensuring deployment stability across various platforms).
