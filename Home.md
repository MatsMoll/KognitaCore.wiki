# Types

  - [DatabaseMigrations](./DatabaseMigrations):
    A class adding the different database migrations needed to run the application
  - [TaskAnswer](./TaskAnswer):
    This is a model that works as a superclass to all submitted answers
    This is also the type that sould be be referenced to in the database
  - [TaskSessionResult](./TaskSessionResult):
    A protocol for a task tha can be practiced on
  - [User.ResetPassword.Token.DatabaseModel](./User_ResetPassword_Token_DatabaseModel)
  - [User.VerifyEmail.Token.DatabaseModel](./User_VerifyEmail_Token_DatabaseModel)
  - [User.ActiveSubject](./User_ActiveSubject)
  - [TestableRepositories](./TestableRepositories)
  - [CleaningError](./CleaningError)
  - [PracticeSession.DatabaseRepository.Errors](./PracticeSession_DatabaseRepository_Errors)
  - [SubjectTest.DatabaseRepository.Errors](./SubjectTest_DatabaseRepository_Errors)
  - [UpdateResultOutcom](./UpdateResultOutcom)
  - [TaskExamSemester](./TaskExamSemester)
  - [TaskDatabaseModel.ExamSemester](./TaskDatabaseModel_ExamSemester):
    The semester a exam was taken
  - [TestSessionRepositoringError](./TestSessionRepositoringError)
  - [User.ResetPassword.Token.Create](./User_ResetPassword_Token_Create)
  - [User.DatabaseRepository.Errors](./User_DatabaseRepository_Errors)
  - [MetricsInstanceFactory](./MetricsInstanceFactory)
  - [PracticeSession.DatabaseRepository](./PracticeSession_DatabaseRepository):
    A database implementation a `PracticeSessionRepository`
  - [DatabaseRepositories](./DatabaseRepositories):
    A representation of different database repositories
    This will lazely init all the repositories in order to improve performance
  - [PageLink](./PageLink)
  - [SubjectTest.TestTask](./SubjectTest_TestTask)
  - [SubjectTest.DetailedResult](./SubjectTest_DetailedResult)
  - [SubjectTest.UserStats](./SubjectTest_UserStats)
  - [SubjectTest.DatabaseRepository](./SubjectTest_DatabaseRepository):
    A database implementation of a `SubjectTestRepository`
  - [Subject.DatabaseRepository](./Subject_DatabaseRepository)
  - [SubjectCompendiumFilter](./SubjectCompendiumFilter)
  - [Subtopic.DatabaseRepository](./Subtopic_DatabaseRepository)
  - [TopicResultContent](./TopicResultContent)
  - [TaskResultContent](./TaskResultContent)
  - [TaskResult.History](./TaskResult_History)
  - [UserResultOverview](./UserResultOverview)
  - [TaskResult.DatabaseRepository](./TaskResult_DatabaseRepository)
  - [SpaceRepetitionTask](./SpaceRepetitionTask)
  - [User.SubjectLevel](./User_SubjectLevel)
  - [TaskResult.Answer](./TaskResult_Answer)
  - [PracticeSession.PracticeParameter](./PracticeSession_PracticeParameter)
  - [TaskSessionAnswer.DatabaseRepository](./TaskSessionAnswer_DatabaseRepository)
  - [TaskSolution.DatabaseRepository](./TaskSolution_DatabaseRepository)
  - [TaskPeerWise](./TaskPeerWise)
  - [TaskContent](./TaskContent)
  - [TaskDiscussion.DatabaseRepository](./TaskDiscussion_DatabaseRepository)
  - [TypingTask.DatabaseRepository](./TypingTask_DatabaseRepository):
    A database implementation of a `TypingTaskRepository`
  - [TaskBetaFormat](./TaskBetaFormat)
  - [MultipleChoiceTask.Submit](./MultipleChoiceTask_Submit):
    The content needed to submit a answer to a `MultipleChoiseTask`
  - [MultipleChoiceTask.DatabaseRepository](./MultipleChoiceTask_DatabaseRepository):
    A database implementation of a `MultipleChoiceTaskRepository`
  - [TaskSessionResult.Representable](./TaskSessionResult_Representable)
  - [TaskCreators](./TaskCreators)
  - [TestSession.DatabaseRepository](./TestSession_DatabaseRepository)
  - [Topic.DatabaseRepository](./Topic_DatabaseRepository):
    A Database implementatino of a `TopicRepository`
  - [TimelyTopic](./TimelyTopic)
  - [Topic.WithTaskCount](./Topic_WithTaskCount)
  - [User.ResetPassword.Token.Create.Data](./User_ResetPassword_Token_Create_Data)
  - [User.ResetPassword.Data](./User_ResetPassword_Data)
  - [User.ResetPassword.Token.DatabaseRepository](./User_ResetPassword_Token_DatabaseRepository)
  - [BasicUserAuthenticator](./BasicUserAuthenticator)
  - [BearerUserAuthenticator](./BearerUserAuthenticator)
  - [SessionUserAuthenticator](./SessionUserAuthenticator)
  - [User.DatabaseRepository](./User_DatabaseRepository):
    A `UserRepository` that uses a database implementation

# Protocols

  - [ExamRepository](./ExamRepository):
    The functionality for a repository handeling exams
  - [ExamSessionRepository](./ExamSessionRepository)
  - [KognitaModelUpdatable](./KognitaModelUpdatable)
  - [KognitaPersistenceModel](./KognitaPersistenceModel):
    A protocol that defines a Model to be used in Kognita
  - [KognitaCRUDModel](./KognitaCRUDModel)
  - [SoftDeleatableModel](./SoftDeleatableModel)
  - [ContentConvertable](./ContentConvertable)
  - [LectureNoteRecapSessionRepository](./LectureNoteRecapSessionRepository)
  - [LectureNoteTakingSessionRepository](./LectureNoteTakingSessionRepository)
  - [LectureNoteRepository](./LectureNoteRepository)
  - [PracticeSessionRepository](./PracticeSessionRepository):
    The functionality needed for a practice session repository
  - [RepositoriesRepresentable](./RepositoriesRepresentable):
    A protocol defining all the different repositories needed to run the service
  - [DeleteModelRepository](./DeleteModelRepository):
    A repository that contains a delete functionality
  - [DatabaseConnectableRepository](./DatabaseConnectableRepository):
    A repository connectiong to a database
  - [ResourceRepository](./ResourceRepository)
  - [SubjectTestRepositoring](./SubjectTestRepositoring):
    The functionality needed for handeling subject tests
  - [SubjectRepositoring](./SubjectRepositoring):
    The functionality needed for to controll the subject functionality
  - [SubtopicRepositoring](./SubtopicRepositoring)
  - [TaskSubmitable](./TaskSubmitable)
  - [TaskSubmitResultable](./TaskSubmitResultable)
  - [TaskResultRepositoring](./TaskResultRepositoring):
    The functionality needed to handle task results
  - [PracticeSessionRepresentable](./PracticeSessionRepresentable)
  - [TaskSubmitResultRepresentable](./TaskSubmitResultRepresentable)
  - [TaskSolutionRepositoring](./TaskSolutionRepositoring)
  - [TaskCreationContentable](./TaskCreationContentable)
  - [TaskDiscussionRepositoring](./TaskDiscussionRepositoring)
  - [TypingTaskRepository](./TypingTaskRepository):
    The functionality needed to handle typing tasks
  - [MultipleChoiseTaskRepository](./MultipleChoiseTaskRepository):
    The functionality needed for handeling multiple choice tasks
  - [TermRepository](./TermRepository)
  - [TestSessionRepresentable](./TestSessionRepresentable)
  - [TestSessionRepositoring](./TestSessionRepositoring)
  - [TopicRepository](./TopicRepository):
    The functionality needed for a repository that handels `Topic`'s
  - [ResetPasswordRepositoring](./ResetPasswordRepositoring)
  - [VerifyEmailSendable](./VerifyEmailSendable)
  - [UserRepresentable](./UserRepresentable)
  - [TokenConfig](./TokenConfig)
  - [UserRepository](./UserRepository):
    A protocol defining the needed functionality for a repository handeling a `User`

# Global Functions

  - [config(app:​)](./config\(app_\))

# Extensions

  - [Application](./Application)
  - [Comparable](./Comparable)
  - [Date](./Date)
  - [EventLoopFuture](./EventLoopFuture)
  - [Exam](./Exam)
  - [LectureNote.Create.Data](./LectureNote_Create_Data)
  - [Model](./Model)
  - [MultipleChoiceTask](./MultipleChoiceTask)
  - [MultipleChoiceTask.Create.Data](./MultipleChoiceTask_Create_Data)
  - [MultipleChoiceTaskChoice.Create.Data](./MultipleChoiceTaskChoice_Create_Data)
  - [PracticeSession](./PracticeSession)
  - [QueryBuilder](./QueryBuilder)
  - [Request](./Request)
  - [SQLSelectBuilder](./SQLSelectBuilder)
  - [Sequence](./Sequence)
  - [Strideable](./Strideable)
  - [String](./String)
  - [Subject](./Subject)
  - [SubjectTest](./SubjectTest)
  - [Subtopic](./Subtopic)
  - [TaskDiscussion](./TaskDiscussion)
  - [TaskDiscussion.Create](./TaskDiscussion_Create)
  - [TaskDiscussionResponse](./TaskDiscussionResponse)
  - [TaskResult](./TaskResult)
  - [TaskSolution](./TaskSolution)
  - [TestSession](./TestSession)
  - [Topic](./Topic)
  - [TypingTask](./TypingTask)
  - [TypingTask.Create.Data](./TypingTask_Create_Data)
  - [User](./User)
  - [User.Create.Data](./User_Create_Data)
  - [User.ResetPassword](./User_ResetPassword)
  - [User.ResetPassword.Token](./User_ResetPassword_Token)
  - [User.VerifyEmail.Token](./User_VerifyEmail_Token)
  - [User.VerifyEmail.Token.DatabaseModel](./User_VerifyEmail_Token_DatabaseModel)
