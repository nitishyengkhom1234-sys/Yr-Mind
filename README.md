# Yr-Mind
it detects about the mental statua anbd personality

import React, { useState, useCallback } from 'react';
import StartScreen from './components/StartScreen';
import QuestionScreen from './components/QuestionScreen';
import SectionBreakScreen from './components/SectionBreakScreen';
import ResultScreen from './components/ResultScreen';
import { BrainIcon } from './components/Icons';
import { GameState } from './types';
import { QUIZ_DATA, MOOD_QUESTION_COUNT } from './constants';

const App: React.FC = () => {
  const [gameState, setGameState] = useState<GameState>('start');
  const [currentQuestionIndex, setCurrentQuestionIndex] = useState(0);
  const [answers, setAnswers] = useState<(number | null)[]>(new Array(QUIZ_DATA.length).fill(null));

  const handleStart = useCallback(() => {
    setGameState('quiz');
  }, []);

  const handleRestart = useCallback(() => {
    setGameState('start');
    setCurrentQuestionIndex(0);
    setAnswers(new Array(QUIZ_DATA.length).fill(null));
  }, []);

  const handleAnswerSelect = useCallback((score: number) => {
    const newAnswers = [...answers];
    newAnswers[currentQuestionIndex] = score;
    setAnswers(newAnswers);
  }, [answers, currentQuestionIndex]);

  const handleNext = useCallback(() => {
    if (currentQuestionIndex === MOOD_QUESTION_COUNT - 1) {
      setGameState('break');
    } else if (currentQuestionIndex < QUIZ_DATA.length - 1) {
      setCurrentQuestionIndex(prev => prev + 1);
    } else {
      setGameState('result');
    }
  }, [currentQuestionIndex]);
  
  const handleContinueFromBreak = useCallback(() => {
    setCurrentQuestionIndex(MOOD_QUESTION_COUNT);
    setGameState('quiz');
  }, []);

  const handlePrev = useCallback(() => {
    if (currentQuestionIndex > 0) {
        // If we are at the start of personality section, jump back to mood section, not break screen
        if(currentQuestionIndex === MOOD_QUESTION_COUNT) {
            setGameState('quiz'); // ensure we are in quiz state
            setCurrentQuestionIndex(prev => prev - 1);
        } else {
            setCurrentQuestionIndex(prev => prev - 1);
        }
    }
  }, [currentQuestionIndex]);

  const renderContent = () => {
    switch (gameState) {
      case 'start':
        return <StartScreen onStart={handleStart} />;
      case 'quiz':
        return (
          <QuestionScreen 
            question={QUIZ_DATA[currentQuestionIndex]}
            currentQuestionIndex={currentQuestionIndex}
            selectedAnswer={answers[currentQuestionIndex]}
            onAnswerSelect={handleAnswerSelect}
            onNext={handleNext}
            onPrev={handlePrev}
          />
        );
      case 'break':
        return <SectionBreakScreen answers={answers} onContinue={handleContinueFromBreak} />;
      case 'result':
        return <ResultScreen answers={answers} onRestart={handleRestart} />;
      default:
        return <StartScreen onStart={handleStart} />;
    }
  };

  return (
    <div className="w-full max-w-lg mx-auto bg-white card rounded-2xl p-6 md:p-8">
      <header className="text-center mb-6 flex items-center justify-center space-x-3">
        <BrainIcon className="w-10 h-10 text-primary-light animate-float" />
        <div>
          <h1 className="text-3xl font-extrabold text-primary-dark tracking-tight">Yr Mind</h1>
          <p className="text-gray-500 text-sm mt-0">A Quick Self-Assessment</p>
        </div>
      </header>
      <main>
        {renderContent()}
      </main>
    </div>
  );
};

export default App;

