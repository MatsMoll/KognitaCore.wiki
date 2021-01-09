# Types

  - [DatabaseMigrations](./DatabaseMigrations):
    A class adding the different database migrations needed to run the application
  - [MetricsInstanceFactory](./MetricsInstanceFactory)
  - [CleaningError](./CleaningError)
  - [PracticeSession.DatabaseRepository](./PracticeSession_DatabaseRepository):
    A database implementation a `PracticeSessionRepository`
  - [PracticeSession.DatabaseRepository.Errors](./PracticeSession_DatabaseRepository_Errors)
  - [DatabaseRepositories](./DatabaseRepositories):
    A representation of different database repositories
    This will lazely init all the repositories in order to improve performance
  - [PageLink](./PageLink)
  - [SubjectTest.TestTask](./SubjectTest_TestTask)
  - [SubjectTest.DetailedResult](./SubjectTest_DetailedResult)
  - [SubjectTest.UserStats](./SubjectTest_UserStats)
  - [SubjectTest.DatabaseRepository](./SubjectTest_DatabaseRepository):
    A database implementation of a `SubjectTestRepository`
  - [SubjectTest.DatabaseRepository.Errors](./SubjectTest_DatabaseRepository_Errors)
  - [Subject.DatabaseRepository](./Subject_DatabaseRepository)
  - [SubjectCompendiumFilter](./SubjectCompendiumFilter)
  - [Subtopic.DatabaseRepository](./Subtopic_DatabaseRepository)
  - [TaskAnswer](./TaskAnswer):
    This is a model that works as a superclass to all submitted answers
    This is also the type that sould be be referenced to in the database
  - [TopicResultContent](./TopicResultContent)
  - [TaskResultContent](./TaskResultContent)
  - [TaskResult.History](./TaskResult_History)
  - [UserResultOverview](./UserResultOverview)
  - [UpdateResultOutcom](./UpdateResultOutcom)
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
  - [TaskExamSemester](./TaskExamSemester)
  - [TaskDatabaseModel.ExamSemester](./TaskDatabaseModel_ExamSemester):
    The semester a exam was taken
  - [TaskBetaFormat](./TaskBetaFormat)
  - [MultipleChoiceTask.Submit](./MultipleChoiceTask_Submit):
    The content needed to submit a answer to a `MultipleChoiseTask`
  - [MultipleChoiceTask.DatabaseRepository](./MultipleChoiceTask_DatabaseRepository):
    A database implementation of a `MultipleChoiceTaskRepository`
  - [TaskSessionResult](./TaskSessionResult):
    A protocol for a task tha can be practiced on
  - [TaskSessionResult.Representable](./TaskSessionResult_Representable)
  - [TaskCreators](./TaskCreators)
  - [TestSessionRepositoringError](./TestSessionRepositoringError)
  - [TestSession.DatabaseRepository](./TestSession_DatabaseRepository)
  - [Topic.DatabaseRepository](./Topic_DatabaseRepository):
    A Database implementatino of a `TopicRepository`
  - [TimelyTopic](./TimelyTopic)
  - [Topic.WithTaskCount](./Topic_WithTaskCount)
  - [User.ResetPassword.Token.DatabaseModel](./User_ResetPassword_Token_DatabaseModel)
  - [User.ResetPassword.Token.Create](./User_ResetPassword_Token_Create)
  - [User.ResetPassword.Token.Create.Data](./User_ResetPassword_Token_Create_Data)
  - [User.ResetPassword.Data](./User_ResetPassword_Data)
  - [User.ResetPassword.Token.DatabaseRepository](./User_ResetPassword_Token_DatabaseRepository)
  - [User.VerifyEmail.Token.DatabaseModel](./User_VerifyEmail_Token_DatabaseModel)
  - [BasicUserAuthenticator](./BasicUserAuthenticator)
  - [BearerUserAuthenticator](./BearerUserAuthenticator)
  - [SessionUserAuthenticator](./SessionUserAuthenticator)
  - [User.ActiveSubject](./User_ActiveSubject)
  - [User.DatabaseRepository](./User_DatabaseRepository):
    A `UserRepository` that uses a database implementation
  - [User.DatabaseRepository.Errors](./User_DatabaseRepository_Errors)
  - [TestableRepositories](./TestableRepositories)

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

  - [config(app:​)](./config\(app:\))
